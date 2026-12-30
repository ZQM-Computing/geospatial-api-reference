# Installation and runtime prerequisites

## Sample-mode Python environment

- Python 3.11+ (README notes CI currently tests Python 3.12).
- Runtime dependencies from `requirements.txt`.
- `requirements-dev.txt` for pytest/development checks.
- Uvicorn to serve the FastAPI app (declared in the runtime requirements).

Create an isolated environment:

Linux/macOS:

```bash
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m pip install -r requirements-dev.txt
```

Windows PowerShell:

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m pip install -r requirements-dev.txt
```

Start sample mode bound to loopback:

```bash
uvicorn app.main:app --host 127.0.0.1 --port 8000
```

Verify the documented sample routes and OpenAPI page locally. Use synthetic data only.

## Optional PostGIS mode

Docker Engine and Compose plugin are required only for the bundled PostGIS stack. Review the Compose file's image versions, ports, volumes, and environment before startup. Bind to loopback and use only the disposable demo database. The README's sample-mode tests do not establish PostGIS integration or full OGC API conformance.

**Status: requirements-based sample-mode install documented; no clean install or PostGIS service was run in this audit.**
