# PolyQA

PolyQA is a FastAPI-powered developer dashboard that turns API requirements, user stories, and acceptance criteria into clean Python Pytest test code — with beautifully rendered Markdown output using the Ayu Dark theme.

![PolyQA Dashboard Screenshot](assets/dashboard.png)

## Team Panthers 🐾

| # | Members |
|---|--------|
| 1 | **Jyotasana** |
| 2 | **Anand Minejes** |
| 3 | **Arpita Matta** |

---

## 📌 Problem Statement (PS)

Writing unit, integration, and edge-case test suites is one of the most time-consuming stages of the software development lifecycle. Developers must manually translate product requirements, API specifications, user stories, and acceptance criteria into runnable test code. This process is:
- ❌ **Time-Consuming:** Writing boilerplate pytest code, setting up mocks, fixtures, and assertions distracts developers from building core features.
- ❌ **Error-Prone & Repetitive:** Manual translations often miss boundary conditions, edge cases, and complex compliance criteria.
- ❌ **Provider Lock-In:** Traditional code generation tools are tied to a single AI model provider, limiting developer flexibility to switch to faster, cheaper, or more accurate alternatives.

## 💡 The Solution

**PolyQA** is an AI-powered developer dashboard that automates the generation of clean, runnable Python `pytest` test code directly from natural language specifications, API requirements, and user stories. 

By acting as an intelligent bridge between product design and quality assurance, PolyQA takes user requirements (either typed into the requirements editor or uploaded via `.txt`, `.json`, `.md`, `.yaml`, or `.yml` files), processes them using state-of-the-art LLMs, and outputs highly-optimized pytest suites instantly.

## 🦄 Why Ours is Unique

- **25+ LLM Models Supported:** Unlike single-model tools, PolyQA offers unprecedented developer flexibility by integrating with direct Google Gemini endpoints and OpenRouter. This provides immediate access to **over 25+ leading Large Language Models** (including Gemini 2.5 Flash, DeepSeek-V4, Meta Llama 3.3, Qwen Coder, Gemma, Nvidia Nemotron, and more).
- **Ayu Dark / GitHub Dark Dual Rendering:** Provides a visually rich, side-by-side split comparison screen enabling developers to toggle dynamically between raw python code and beautifully styled markdown (with custom code highlights and tables).
- **Graceful Fallbacks & Keys Masking:** Automatically masks sensitive API keys in provider error logs, and runs smart backend fallbacks to stable free models (like `qwen/qwen3-coder:free`) if a requested model goes offline.

## 🚀 Innovation

- **Dynamic Context Parsing & Test Categorization:** PolyQA goes beyond naive text prompting by parsing requirements files and categorizing the generation task into specific test types: **Unit**, **Integration**, or **Edge-Case** testing.
- **Zero-Config deployment:** The application is built using a lightweight FastAPI backend and vanilla JS frontend, optimized for instant Serverless deployments on platforms like Vercel with zero overhead.

## 📈 Scalability

- **Asynchronous & Stateless Backend:** Built using Python's ASGI standards (FastAPI + Uvicorn) and standard request pooling, making it highly scalable and capable of handling thousands of concurrent test-generation requests.
- **Modular Provider Architecture:** The backend features a plug-and-play AI provider structure (`ai_service.py`). New models, custom APIs, or local LLM runtimes (like Ollama) can be added in minutes without touching core UI/dashboard routes.
- **Client-Side Rendering:** By relying on client-side Markdown rendering via `marked.js` and `highlight.js`, the server keeps its memory footprint minimal, delegating rendering load to the client's browser.

## 🛠️ How It Will Help Developers

1. **Boost Development Velocity:** Save hours of writing setup boilerplate, fixtures, and mock wrappers. Generates production-ready pytest scripts in seconds.
2. **Increase Test Coverage:** Explicitly request edge-case suites to discover hidden boundary conditions and logic errors before they hit production.
3. **Multi-Model Benchmarking:** Test code generation quality across 25+ different LLMs to see which model writes the best tests for your specific domain.
4. **Seamless Integration:** Direct clipboard copy features and export tools (`.py` code and `.md` documentation) allow developers to drop tests directly into their existing CI/CD pipelines.

---

## Features

- Generate Pytest test cases from natural language project context.
- **Markdown output** with Ayu Dark / GitHub Dark themed rendering — different colors for headings, code, tables, and text.
- **Export as `.md`** file with full syntax-highlighted code blocks, summary tables, and metadata.
- **Export as `.py`** for raw Python test code.
- Toggle between **Code view** and **Markdown view** in the output panel.
- Switch between direct Google Gemini and OpenRouter models.
- Use current OpenRouter free model IDs, with a backend fallback when a stale model slug is submitted.
- Upload `.txt`, `.json`, `.md`, `.yaml`, or `.yml` files into the requirements editor.
- Copy generated code or markdown to the clipboard.
- Mask API keys in provider error messages before returning them to the UI.

## Tech Stack

- Backend: FastAPI, Python ASGI
- Frontend: HTML, vanilla JavaScript, Tailwind CSS CDN, Material Symbols
- Markdown: [marked.js](https://github.com/markedjs/marked) + [highlight.js](https://highlightjs.org/) (GitHub Dark theme)
- Deployment: Vercel Python runtime using the root `app.py` entrypoint

## Project Structure

```text
.
|-- app.py                  # FastAPI entrypoint used by Vercel and local dev
|-- ai_service.py           # Gemini/OpenRouter provider logic
|-- requirements.txt        # Runtime Python dependencies
|-- api/templates/          # Static HTML dashboard pages
|-- assets/                 # README/dashboard assets
`-- .env.example            # Environment variable template
```

## Local Setup

1. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

2. Create a `.env` file in the project root:

   ```env
   GEMINI_API_KEY=your_gemini_key
   OPENROUTER_API_KEY=your_openrouter_key
   ```

3. Start the local server:

   ```bash
   python -m uvicorn app:app --host 127.0.0.1 --port 8000 --reload
   ```

4. Open:

   ```text
   http://127.0.0.1:8000
   ```

## Vercel Deployment

This project uses Vercel's FastAPI zero-config path. The root `app.py` file exposes the FastAPI instance as `app`, so no `vercel.json` is required.

1. Push the repository to GitHub.
2. Import the repository in Vercel.
3. Add environment variables in Vercel Project Settings:
   - `GEMINI_API_KEY`
   - `OPENROUTER_API_KEY`
4. Deploy.

After deployment, hard refresh the site if the browser still shows an old OpenRouter model in the dropdown.

## API

### `GET /`

Serves the main dashboard.

### `GET /code`

Serves the alternate generated-code page.

### `POST /api/generate`

Generates Pytest code.

Request body:

```json
{
  "project_context": "Describe the API or feature to test",
  "model_choice": "gemini",
  "model_name": "",
  "test_type": "unit"
}
```

Supported values:

- `model_choice`: `gemini`, `openrouter`
- `test_type`: `unit`, `integration`, `edge`

Response body:

```json
{
  "code": "def test_example():\n    assert True",
  "elapsed": 1.23,
  "test_count": 1
}
```

## Notes

- `.env` files are ignored by Git.
- `.env.example` is intentionally tracked as a template.
- If OpenRouter removes a model ID, the backend falls back to `qwen/qwen3-coder:free`.
- The markdown output uses the **Ayu Dark** color theme with distinct colors for headings (gold, orange, green, purple), code blocks, tables, and body text.

