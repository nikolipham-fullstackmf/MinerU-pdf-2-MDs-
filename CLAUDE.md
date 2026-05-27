# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

MinerU is a document parsing tool that converts PDF, images, DOCX, PPTX, and XLSX into Markdown and JSON. It is packaged as `mineru` on PyPI and supports Python 3.10–3.13.

## Installation & Setup

```bash
# Full install (VLM + pipeline + Gradio UI)
pip install -e ".[core]"

# Minimal install for test suite
pip install -e ".[test]"

# Platform-specific extras (installed automatically by `all`)
pip install -e ".[vllm]"       # Linux: vLLM inference
pip install -e ".[lmdeploy]"   # Windows: LMDeploy inference
pip install -e ".[mlx]"        # macOS: MLX inference
```

## Running Tests

```bash
# Run the full end-to-end test suite (requires pipeline deps)
coverage run        # runs pytest on tests/unittest/test_e2e.py per pyproject.toml

# Run a single test function
pytest tests/unittest/test_e2e.py::test_pipeline_with_two_config -s

# Generate coverage report
python tests/get_coverage.py

# Clean previous coverage data
python tests/clean_coverage.py
```

The CI workflow (`cli.yml`) uses `uv` for environment setup and runs the full coverage pipeline.

## CLI Entry Points

Defined in `pyproject.toml` under `[project.scripts]`:

| Command | Module |
|---------|--------|
| `mineru` | `mineru.cli.client:main` — orchestration client |
| `mineru-api` | `mineru.cli.fast_api:main` — FastAPI server |
| `mineru-router` | `mineru.cli.router:main` — multi-GPU load-balancer |
| `mineru-gradio` | `mineru.cli.gradio_app:main` — Gradio WebUI |
| `mineru-models-download` | `mineru.cli.models_download:download_models` |
| `mineru-vllm-server` | `mineru.cli.vlm_server:vllm_server` |
| `mineru-lmdeploy-server` | `mineru.cli.vlm_server:lmdeploy_server` |
| `mineru-openai-server` | `mineru.cli.vlm_server:openai_server` |

## Architecture

### Request Flow

`mineru` CLI (client.py) → spawns or connects to `mineru-api` (fast_api.py) → dispatches to a backend → produces output files

1. **`mineru` CLI** (`cli/client.py`): Async orchestration layer. Collects input documents, plans batched tasks (bin-packing for `pipeline` backend), submits them to `mineru-api` via HTTP, polls for completion, downloads result ZIPs, and optionally generates visualizations.

2. **`mineru-api`** (`cli/fast_api.py`): FastAPI server with an `AsyncTaskManager` that queues and processes parse jobs. Exposes:
   - `POST /file_parse` — synchronous parse (waits for result)
   - `POST /tasks` — async task submission (returns `task_id`)
   - `GET /tasks/{task_id}` — status polling
   - `GET /tasks/{task_id}/result` — result download
   - `GET /health` — health check with protocol version

3. **`mineru-router`** (`cli/router.py`): Proxy router for multi-GPU deployments. Implements the same API interface as `mineru-api` and load-balances across upstream `mineru-api` instances.

### Parse Backends (`mineru/backend/`)

Three backend families, each following the same pattern: `*_analyze.py` → `*_magic_model.py` / `model_output_to_middle_json.py` → `*_middle_json_mkcontent.py`:

- **`pipeline/`** — Traditional ML pipeline using layout detection (`PP-DocLayoutV2`), OCR (`paddleocr_torch`), formula recognition (`Unimernet`/`PPFormulaNet`), and table recognition (`SlaNet+`/`UNet`). Runs on CPU or GPU. Supports `txt` and `ocr` parse methods. Uses a `ModelSingleton` per `(lang, formula_enable, table_enable)` key.

- **`vlm/`** — Vision-Language Model backend. Uses `MinerUClient` from `mineru-vl-utils` to call a VLM (local auto-engine or remote HTTP client via OpenAI-compatible API). Supports async inference (`aio_doc_analyze`).

- **`hybrid/`** — Combines native PDF text extraction with VLM for regions that need it. Requires `mineru[pipeline]` (torch). Exposes both sync and async entry points.

- **`office/`** — Native parsers for DOCX (`docx_analyze.py`), PPTX (`pptx_analyze.py`), and XLSX (`xlsx_analyze.py`). Does not require ML models for basic extraction.

### Middle JSON

All backends convert their raw model output to a common **"middle JSON"** intermediate format (`*_model_output_to_middle_json.py`) before generating the final output via `*_middle_json_mkcontent.py`. The middle JSON has a `pdf_info` key containing page-level block data.

### Output Formats (`MakeMode` enum)

- `MM_MD` (`mm_markdown`) — multimodal Markdown with images
- `NLP_MD` (`nlp_markdown`) — plain-text Markdown
- `CONTENT_LIST` — structured JSON content list
- `CONTENT_LIST_V2` — extended content list schema

### Output Directory Structure

For a document named `{stem}` processed with backend `{backend}` and method `{method}`:
- `pipeline`: `output/{stem}/{method}/`
- `vlm`: `output/{stem}/vlm/`
- `hybrid`: `output/{stem}/hybrid_{method}/`
- `office` (DOCX/PPTX/XLSX): `output/{stem}/office/`

Within each parse dir: `{stem}.md`, `{stem}_middle.json`, `{stem}_model.json`, `{stem}_content_list.json`, `images/`.

### Data I/O (`mineru/data/`)

`DataReader`/`DataWriter` abstract base classes with implementations:
- `FileBasedDataReader` / `FileBasedDataWriter` — local filesystem
- `S3DataReader` / `S3DataWriter` — S3-compatible object storage

### Model Layer (`mineru/model/`)

- `layout/` — `PP-DocLayoutV2` for document layout detection
- `ocr/` — PyTorch-based PaddleOCR wrappers
- `mfr/` — Math formula recognizers (`Unimernet`, `PPFormulaNetPlusM`)
- `table/` — Table structure recognition (`SlaNet+`, `UNet`)
- `vlm/` — VLM server wrappers (`vllm_server.py`, `lmdeploy_server.py`)
- `docx/`, `pptx/`, `xlsx/` — Native Office format parsers

## Configuration

### Config File (`~/mineru.json`)

Copy `mineru.template.json` → `~/mineru.json`. Key fields:
- `bucket_info` — S3 credentials per bucket
- `models-dir` — local paths for `pipeline` and `vlm` model directories; leave empty to use auto-download
- `latex-delimiter-config` — LaTeX display/inline delimiter overrides
- `llm-aided-config` — optional LLM-assisted post-processing (e.g., title merging)

Config file path can be overridden via `MINERU_TOOLS_CONFIG_JSON` env var.

### Key Environment Variables

| Variable | Purpose |
|----------|---------|
| `MINERU_MODEL_SOURCE` | `huggingface` (default) or `modelscope` (proxy-free China download) |
| `MINERU_DEVICE_MODE` | Force device: `cuda`, `cpu`, `mps`, `npu`, etc. |
| `MINERU_LOG_LEVEL` | Log verbosity (default `INFO`) |
| `MINERU_FORMULA_ENABLE` | Override formula parsing (`true`/`false`) |
| `MINERU_TABLE_ENABLE` | Override table parsing (`true`/`false`) |
| `MINERU_PROCESSING_WINDOW_SIZE` | Pages per pipeline batch window (default 64) |
| `MINERU_API_MAX_CONCURRENT_REQUESTS` | Parallel requests for `mineru-api` (default 3; always 1 on macOS) |
| `MINERU_API_OUTPUT_ROOT` | Output root for `mineru-api` (default `./output`) |
| `MINERU_API_TASK_RETENTION_SECONDS` | How long to keep completed task data (default 86400) |
| `MINERU_API_ENABLE_FASTAPI_DOCS` | Enable `/docs` and `/redoc` (default `1`) |
| `MINERU_API_SHUTDOWN_ON_STDIN_EOF` | Graceful shutdown when stdin closes (used by `client.py` for subprocess management) |

## Key Conventions

- `BlockType` (string constants class) and `ContentType` / `ContentTypeV2` live in `mineru/utils/enum_class.py` — they define the block taxonomy used throughout all backends and output formatters.
- `ModelSingleton` pattern is used in both `pipeline` and `vlm` backends to share model instances across calls within a process.
- Task stems are normalized to ≤200 UTF-8 bytes (`normalize_task_stem`) and de-duplicated within a batch to avoid filesystem collisions.
- The `hybrid-*` backends have a runtime dependency on `torch` (from `mineru[pipeline]`). This is checked lazily via `importlib.util.find_spec("torch")` to allow the base package to install without pipeline deps.
- `TORCH_CUDNN_V8_API_DISABLED=1` is set at import time in `client.py`, `fast_api.py`, and `common.py` to work around a known cuDNN compatibility issue.

## Building & Publishing

```bash
# Build wheel
python -m build --wheel

# Version is managed in mineru/version.py (auto-updated from git tags via update_version.py)
python update_version.py
```

Releases are triggered by tags ending in `released` (e.g., `v3.1.0released`) via `.github/workflows/python-package.yml`.
