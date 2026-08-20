# Restaurant Finder Cloud Run Deployment

This repository contains the complete **Restaurant Finder** application and agent. It is a full-stack demo showcasing an agent that uses the **Agent-to-User Interface (A2UI)** protocol to render rich, interactive UI components (such as lists, forms, and confirmations) dynamically in a web frontend.

The project bundles a **Lit frontend**, a **Python A2A (Agent-to-Agent/App) agent** powered by the Google Agent Development Kit (ADK), and a Python SDK for parsing and validating A2UI messages.

---

## Screenshots

<p align="center">
  <img src="doc/restaurant-finder1.png" alt="Restaurant Finder query" width="32%" />
  <img src="doc/restaurant-finder3.png" alt="Restaurant reservation form" width="32%" />
  <img src="doc/restaurant-finder4.png" alt="Restaurant results with the A2UI JSON inspector" width="32%" />
</p>

---

## Prerequisites

Before building or running the application, ensure you have the following installed on your local machine:

* **Node.js 20+** and **Yarn** (with Corepack enabled) — for compiling the Lit frontend.
* **Python 3.12+** — for running the local Python server and learning scripts.
* **Docker** — for building and running local container images.
* **Google Cloud SDK (`gcloud`)** — for deploying to Google Cloud Run.
* **An active GCP Project** with billing and Vertex AI enabled.

---

## How the App and Agent Work

The container runs a single Python process on the port assigned by Cloud Run. A **Starlette application** serves the compiled static Lit frontend, hosts local restaurant fallback images, and handles incoming A2A JSON-RPC requests on the same origin. This unified design avoids Cross-Origin Resource Sharing (CORS) complexities and simplifies routing.

```mermaid
flowchart LR
    Browser["Browser<br/>Lit frontend"]
    Vertex["Vertex AI<br/>Gemini"]
    Places["Google Places API<br/>optional photos"]

    subgraph CloudRun["Cloud Run container"]
        Server["Starlette application<br/>A2A server"]
        Static["Compiled frontend<br/>and images"]
        Agent["Restaurant agent<br/>Google ADK"]
        Lookup["Restaurant lookup tool"]
        Data["Fallback restaurant data<br/>and A2UI examples"]
    end

    Browser -->|"GET /"| Server
    Server --> Static
    Browser -->|"A2A JSON-RPC<br/>POST /"| Server
    Server --> Agent
    Agent --> Lookup
    Lookup -->|"Maps-grounded search"| Vertex
    Lookup -->|"If live search fails"| Data
    Agent -->|"Answer and A2UI schema"| Vertex
    Vertex -->|"Text and A2UI JSON"| Agent
    Agent -.->|"Photo lookup when configured"| Places
    Agent -->|"A2A response"| Browser
```

### Flow of Execution

1. **Frontend Load**: The browser loads the compiled Lit web app from the root path `/`.
2. **Discovery**: The frontend reads `/.well-known/agent-card.json` to discover the agent's metadata, URL endpoint, and supported A2UI extensions/versions.
3. **RPC Request**: When the user sends a message, the client posts an A2A JSON-RPC request to `/` outlining the user input and the client's supported A2UI capabilities.
4. **Live Search Grounding**: The ADK agent receives the message. If the user is searching for restaurants, it invokes the `get_restaurants` tool, which queries **Gemini** with **Google Maps grounding** to fetch live restaurant listings.
5. **Data Fallback**: If the live grounded search fails or returns no results, the tool automatically falls back to pre-bundled mock data for New York restaurants (contained in `agent/restaurant_data.json`).
6. **Photo Post-Processing**: The agent processes image links. If `GOOGLE_PLACES_API_KEY` is supplied, it calls the Google Places API to dynamically swap local/Unsplash placeholders with real Google Places photos.
7. **UI Generation & Validation**: The agent asks Gemini to generate the interactive interface described in the system prompt. The pre-compiled A2UI SDK validates the returned JSON against the official schema and streams individual segments back to the client.
8. **Interactive Rendering**: The Lit client parses the streaming response parts and renders interactive components like restaurant item lists or reservation forms. When a user submits a form, a stateful action is sent back to the same endpoint.

> [!NOTE]
> Streaming is enabled by default. Because A2UI segments reach the client as they are generated, optional Google Places photo replacements (which require a blocking post-processor step) only apply to the final compiled response message. Local and Unsplash fallback images are generated in real-time during the stream.
> 
> Sessions, memory, and A2A tasks are maintained **in-memory** within the container instance. They are not persisted to database storage, nor are they shared between multiple autoscaled Cloud Run instances.

---

## Project Structure & Customization

If you want to customize this agent or reuse it for a different vertical, look at these key directories and files:

| File / Folder | Purpose | Customization Tips |
| :--- | :--- | :--- |
| **`agent/agent.py`** | Main agent orchestration, validation, and retry logic. | Adjust retry limits, session limits, or validation thresholds. |
| **`agent/tools.py`** | Custom python tools, including `get_restaurants` with live Maps Grounding. | Modify search prompts, filtering, or add entirely new tools. |
| **`agent/prompt_builder.py`** | Dynamically constructs system instructions and UI guidelines. | Customize instructions, specify when to trigger certain templates (forms/lists). |
| **`agent/restaurant_data.json`** | Pre-defined New York restaurant fallback database. | Replace with your own local directory or database mocks. |
| **`sdk/`** | Bundled A2UI Agent & Core Python SDK packages. | Handles core JSON parsing, validation, and schema conversion. |
| **`frontend-src/`** | The Lit web application source files (TypeScript + Vite). | Change UI colors, themes, layout, or vendor dependencies. |
| **`frontend/`** | Compiled static assets output by the Vite build. | Served directly by the python backend. Do not edit directly! |

---

## Configuration

Before running the build, development server, or deployment scripts, copy the template `.env.example` file:

```bash
cp .env.example .env
```

Edit the `.env` file to set your GCP configuration and credentials. Values defined here take precedence over shell environment variables:

* `IMAGE_NAME`: Local Docker image tag (e.g., `restaurant-finder:local`).
* `PROJECT_ID`: Your Google Cloud Project ID.
* `SERVICE_NAME`: The name of the Cloud Run service (defaults to `restaurant-finder`).
* `REGION`: Target Cloud Run region (defaults to `us-central1`).
* `GOOGLE_GENAI_USE_VERTEXAI`: Set to `TRUE` to use Vertex AI Gemini models.
* `MODEL_NAME`: The model used for agent logic and search grounding (e.g., `gemini-3-flash-preview` or `gemini-1.5-flash`).
* `PORT` & `AGENT_URL`: Local server binding settings (defaults to port `10002` to align with the frontend configuration).

---

## Running Locally

You can run the application locally either natively with Python (recommended for rapid development and debugging) or inside a local Docker container.

### Option A: Running Natively (Python)

1. **Install Python dependencies**:
   ```bash
   pip install -r requirements.txt
   ```
   *(Or, if you use [uv](https://github.com/astral-sh/uv), let uv handle requirements during run — see below).*

2. **Build the Frontend**:
   Compile the Lit source files into the static distribution directory:
   ```bash
   ./build-frontend.sh
   ```

3. **Run the Server**:
   ```bash
   python agent/cloud_run_app.py
   ```
   *Alternatively, run instantly via `uv`:*
   ```bash
   uv run --with-requirements requirements.txt python agent/cloud_run_app.py
   ```

4. **Access the App**:
   Open [http://localhost:10002](http://localhost:10002) in your browser.

---

### Option B: Running in a Docker Container

1. **Build the Docker Image**:
   Rebuilds the frontend and packages the entire app into a Docker container:
   ```bash
   ./build.sh
   ```

2. **Run the Container**:
   Pass your local environment variables into the container and map the configured local port:
   ```bash
   docker run -p 10002:10002 --env-file .env restaurant-finder:local
   ```
   *(Ensure the `PORT` and `AGENT_URL` variables in your `.env` are set to `10002`).*

3. **Access the App**:
   Open [http://localhost:10002](http://localhost:10002) in your browser.

---

## Live Google Places Photos (Optional)

To enable live, high-quality images from the Google Places database instead of Unsplash fallbacks, you need a Google Places API key:

1. Enable the **Places API** in your Google Cloud Console.
2. Generate an API Key and restrict it appropriately for security.
3. Add the key to your `.env` file:
   ```bash
   GOOGLE_PLACES_API_KEY=your-google-places-api-key
   ```

The `deploy.sh` script will automatically pick up this environment variable and configure it for your Cloud Run service.

> [!CAUTION]
> For production environments, do not deploy with secrets exposed as raw environment variables. Instead, store your key in **Secret Manager** and map it as a volume or secure environment variable to the Cloud Run service.

---

## A2UI Learning Scripts

The repository includes two utility scripts to test and examine A2UI payload schema parsing, validation, and generation independently of the web frontend:

* `learn_a2ui.py`: Parses and validates two sample A2UI responses (one valid, one invalid) against the schema.
* `learn_a2ui_gemini.py`: Assembles an A2UI system prompt, requests Gemini to generate a mock booking reservation interface, and validates the returned output.

To execute them using `uv`:

```bash
uv run --with-requirements requirements.txt learn_a2ui.py
uv run --with-requirements requirements.txt learn_a2ui_gemini.py
```

These learning scripts are excluded from the final Cloud Run container image via `.dockerignore`.

---

## Deploying to Cloud Run

The `./deploy.sh` script automates enabling the necessary Google Cloud services, compiling the latest frontend assets, uploading source files to Cloud Build, and establishing the Cloud Run service.

### GCP IAM & API Requirements

Before running the deployment script, ensure:
1. Your CLI is authenticated: `gcloud auth login`
2. You have selected the correct project: `gcloud config set project YOUR_PROJECT_ID`

#### Required Cloud APIs
The deploy script automatically attempts to enable:
* Cloud Run Admin API (`run.googleapis.com`)
* Cloud Build API (`cloudbuild.googleapis.com`)
* Artifact Registry API (`artifactregistry.googleapis.com`)
* Vertex AI API (`aiplatform.googleapis.com`)

*If using live Places photos, you must manually enable the Places API (`places.googleapis.com`).*

#### Required IAM Permissions
The Google Cloud identity running the container (the **Cloud Run Service Account**) must have the following IAM role to communicate with Gemini:
* **Vertex AI User** (`roles/aiplatform.user`)

### Trigger Deployment

Run the deploy script from the root directory:

```bash
./deploy.sh
```

To deploy with an alternative configuration file (e.g., for production), override the `ENV_FILE` path:

```bash
ENV_FILE=/path/to/production.env ./deploy.sh
```

To use a Gemini API key (e.g., from Google AI Studio) stored securely in GCP Secret Manager instead of Vertex AI, provide the secret name:

```bash
GEMINI_API_KEY_SECRET=my-gemini-key ./deploy.sh
```
