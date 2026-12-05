# Vietnam Real Estate Intelligence

Vietnam Real Estate Intelligence is an interactive data visualization and AI-assisted
analysis project for Vietnamese residential real estate listings. It combines a
Streamlit dashboard with a FastAPI backend, a local Ollama model, and a sandboxed
Python code execution flow.

The project is organized as:

| Component | Technology | Purpose |
| --- | --- | --- |
| Dashboard | Streamlit, Pandas, Plotly | Browse and visualize the cleaned listing dataset |
| Backend | FastAPI, SQLite, Ollama | Generate analysis code, execute approved code, and store logs |
| Data | CSV, GeoJSON, Jupyter Notebook | Preprocess listings and support geographic analysis |

## Features

- **Interactive overview:** listing counts, average and median prices, price per m²,
  provinces, districts, and area or price segments.
- **Geographic analysis:** Vietnam choropleth, province/district comparisons, and
  geographic drill-down.
- **Price-driver analysis:** area-versus-price plots, correlation heatmaps, and
  comparisons by legal status and furniture state.
- **Market segmentation:** area groups, price segments, and market structure.
- **AI-assisted analysis:** describe an analysis in natural language to generate
  Python code for the active dashboard context.
- **Human approval workflow:** review or edit generated code before execution.
- **Safe execution:** AST validation, an allowed-library whitelist, forbidden-call
  checks, timeouts, and result persistence.
- **Automatic code repair:** send failed code and the runtime error back to the
  model for a corrected version.
- **Result interpretation:** use the local model to explain successful output in
  Vietnamese.

## Project structure

```text
.
├── frontend/
│   ├── app.py                 # Streamlit application entry point
│   ├── components/            # Chat, code editor, logs, and result UI
│   ├── pages/                 # Dashboard analysis tabs
│   ├── services/              # Backend API and mock client services
│   ├── assets/                # Vietnam province GeoJSON
│   ├── data_loader.py         # Cached dataset loading
│   └── filters.py             # Shared dashboard filters
├── backend/
│   ├── main.py                # FastAPI application entry point
│   ├── routers/               # AI, execution, and log endpoints
│   ├── config.py              # Model, dataset, timeout, and storage settings
│   ├── model_parsing.py       # Parse model code/explanation output
│   └── storage/               # SQLite logs and execution artifacts
├── Data/
│   ├── raw/                   # Source listing CSV files
│   ├── processed/             # Cleaned house_price_clean.csv
│   ├── crawler/               # Data collection script
│   └── notebooks/             # Data preprocessing and EDA notebooks
├── 02_eda_visualization.ipynb # Additional exploratory analysis
└── ai-guide-v2.pdf            # Project AI implementation guide
```

## Dataset

The dashboard uses `Data/processed/house_price_clean.csv`. It contains cleaned
listing fields such as address, province, district, area, frontage, legal status,
furniture state, bedrooms, bathrooms, price, and calculated `Price_per_m2`.

In the dataset and UI:

- `Price` is in **billions of Vietnamese dong (tỷ đồng)**.
- `Area` is in **square metres (m²)**.
- `Price_per_m2` is `Price / Area`.
- `Area_Group` and `Price_Segment` are precomputed categories.

The raw source files are in `Data/raw/`. The crawler and preprocessing workflow are
located in `Data/crawler/crawler.py` and `Data/notebooks/`.

## Prerequisites

- Python 3.11 or later
- [Ollama](https://ollama.com/) running on the backend host
- Enough local resources to run the configured model

The backend defaults to the Ollama model `qwen3.5:9b`.

## Installation

Create and activate a virtual environment from the repository root:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r backend/requirements.txt
python -m pip install -r frontend/requirements.txt
```

On Windows PowerShell, activate the environment with:

```powershell
.venv\Scripts\Activate.ps1
```

Start Ollama and pull the configured model:

```bash
ollama serve
ollama pull qwen3.5:9b
```

If `ollama serve` is already running, start only the pull command in another
terminal.

## Run locally

Open three terminals in the repository root.

**Terminal 1: Ollama**

```bash
ollama serve
```

**Terminal 2: FastAPI backend**

```bash
cd backend
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

Verify the API with `http://localhost:8000/health`.

**Terminal 3: Streamlit dashboard**

```bash
export BACKEND_BASE_URL=http://localhost:8000
streamlit run frontend/app.py
```

On Windows PowerShell:

```powershell
$env:BACKEND_BASE_URL="http://localhost:8000"
streamlit run frontend/app.py
```

Open the URL printed by Streamlit, normally `http://localhost:8501`.

The FastAPI interactive documentation is available at
`http://localhost:8000/docs`.

## Configuration

Backend environment variables:

| Variable | Default | Purpose |
| --- | --- | --- |
| `OLLAMA_HOST` | `http://localhost:11434` | Ollama API address |
| `OLLAMA_MODEL` | `qwen3.5:9b` | Model used for generation, fixing, and interpretation |
| `DATASET_PATH` | `Data/processed/house_price_clean.csv` | Dataset loaded for code execution |
| `LOG_DB_PATH` | `storage/logs.db` | SQLite log database |
| `RESULTS_DIR` | `storage/results` | Persisted execution artifacts |
| `EXECUTE_TIMEOUT_SECONDS` | `15` | Code execution timeout |

Frontend environment variables:

| Variable | Default | Purpose |
| --- | --- | --- |
| `BACKEND_BASE_URL` | `http://localhost:8000` | FastAPI base URL |

Example:

```bash
export OLLAMA_MODEL=qwen2.5:7b
export OLLAMA_HOST=http://localhost:11434
export BACKEND_BASE_URL=http://localhost:8000
```

## API overview

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/health` | Backend health check |
| `POST` | `/ai/generate` | Generate Python code and an explanation |
| `POST` | `/ai/fix` | Generate a corrected version after execution fails |
| `POST` | `/ai/interpret` | Interpret a completed result in natural language |
| `POST` | `/execute/run` | Execute explicitly approved code |
| `GET` | `/execute/result/{request_id}` | Retrieve a persisted result |
| `GET` | `/logs/{request_id}` | Retrieve a request log |
| `GET` | `/logs/?limit=50` | Retrieve recent logs |

## Analysis workflow

1. Select dashboard filters or open one of the analysis tabs.
2. Ask the AI for an analysis in the chat dialog.
3. Review or edit the generated Python code.
4. Approve the code before it is executed.
5. Inspect chart, table, image, text, or multi-result output.
6. Read the AI's Vietnamese interpretation of the successful result.

Execution results and SQLite logs remain in `backend/storage/`. The dashboard does
not modify the source dataset.

## Security model

The backend validates generated code before execution. Validation rejects:

- imports outside the allowed library list;
- forbidden calls such as `open`, `exec`, `eval`, and `compile`;
- access to dangerous modules or attributes;
- code that cannot be parsed as valid Python.

Approved code runs in a subprocess with a timeout and does not receive direct
write access through the generation guidance. This is a development sandbox, not a
full OS-level isolation boundary; deploy it only on a trusted host or add stronger
container isolation for untrusted users.

## Development

Useful notebooks:

```bash
jupyter notebook Data/notebooks/01_data_preprocessing.ipynb
jupyter notebook Data/notebooks/02_eda_visualization.ipynb
jupyter notebook 02_eda_visualization.ipynb
```

The repository also includes a VS Code dev container that can start the Streamlit
application on port 8501.
