# Get Started with Google Agent Development Kit (ADK)

Hands-on reference implementations completed in Google Cloud's **Get Started with Agent Development Kit (ADK)** lab, covering three core ADK agent patterns on **Vertex AI**:

1. **Search-Grounded Single Agent (`my_google_search_agent/`)** — Uses ADK's built-in `google_search` tool for fact-based web grounding with configurable `HttpRetryOptions`.
2. **Programmatic Runner & Structured Output (`app_agent/`)** — Async `App` + `InMemoryRunner` + `Session` execution enforcing typed JSON responses via a Pydantic `output_schema` (`CountryCapital`) and streaming logs to **Google Cloud Logging**.
3. **Multi-Agent Fact-Checking Pipeline (`llm_auditor/`)** — A `SequentialAgent` orchestrating two specialized sub-agents:
   - **`critic_agent`** — Identifies factual claims, verifies them via `google_search`, and appends formatted citation links in `after_model_callback` (`_render_reference`).
   - **`reviser_agent`** — Rewrites the draft using verified critic findings and strips the `---END-OF-EDIT---` sentinel via `after_model_callback`.

## Architecture Overview

```mermaid
flowchart LR
    User["User Prompt"] --> Search["my_google_search_agent<br/>(google_search tool)"]
    User --> App["app_agent<br/>(InMemoryRunner + Pydantic output_schema)"]
    User --> Seq["llm_auditor (SequentialAgent)"]
    subgraph Pipeline["Sequential Fact-Checking Pipeline"]
        Critic["critic_agent<br/>(google_search + citation callback)"] --> Reviser["reviser_agent<br/>(cleanup callback)"]
    end
    Seq --> Critic
    Reviser --> Output["Verified Response"]
    Search -.-> Logging["callback_logging.py<br/>(Google Cloud Logging)"]
    Pipeline -.-> Logging
    App -.-> Logging
```

## Project Structure

```text
.
├── my_google_search_agent/    # Single agent with built-in Google Search grounding
├── app_agent/                 # Async InMemoryRunner app with Pydantic output_schema
├── llm_auditor/               # SequentialAgent pipeline (critic -> reviser)
│   └── sub_agents/
│       ├── critic/            # Web claim verification + citation rendering callback
│       └── reviser/           # Final answer refinement + sentinel cleanup callback
├── adk_utils/                 # ADK BasePlugin (LabExUtils) for HTTP 429 fallback handling
├── callback_logging.py        # Before/after model and tool hooks for Cloud Logging
├── requirements.txt           # Python dependencies
├── .env.example               # Environment variable template (no credentials included)
└── .gitignore
```

## Local Setup

1. **Install dependencies:**
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   ```
2. **Authenticate with Google Cloud:**
   ```bash
   gcloud auth application-default login
   ```
3. **Configure environment variables:** Copy `.env.example` to `.env` inside the agent folder you want to run (e.g., `my_google_search_agent/.env`, `app_agent/.env`, or `llm_auditor/.env`) and set `GOOGLE_CLOUD_PROJECT`, `GOOGLE_CLOUD_LOCATION`, and `MODEL`.
4. **Run an agent:**
   ```bash
   # Launch the ADK Dev Web UI (from the project root)
   adk web

   # Or run the programmatic structured-output app
   python3 app_agent/agent.py
   ```

## Attribution

Based on the Google Cloud *Get Started with Agent Development Kit (ADK)* lab and Google LLC Apache 2.0 sample code (`llm_auditor`). All temporary lab project IDs and `.env` files have been excluded.
