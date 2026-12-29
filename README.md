# imgdrive-fastapi

Lightweight self-hosted cloud storage API and photo gallery built with **FastAPI**, **SQLModel**, and **SQLite**.

## Requirements

- Python 3
- FastAPI
- SQLModel
- `aiofiles`
- Jinja2
- Uvicorn *(recommended to run the FastAPI server)*

*(Note: `pathlib` and `contextlib` are part of the Python standard library and do not need to be installed separately.)*

## Installation & Setup

Clone the repository:

```bash
git clone https://github.com/OCOYE/imgdrive-fastapi.git
cd imgdrive-fastapi
```

Create and activate a virtual environment:

```bash
python -m venv venv
source venv/bin/activate
```

Install the dependencies:

```bash
pip install fastapi sqlmodel aiofiles jinja2 uvicorn
```

Start the server:

```bash
uvicorn main:app --reload
```
*(Ajuste `main:app` caso o arquivo principal ou a variável do FastAPI tenha outro nome.)*

## Usage

Once the server is running:

- **Photo Gallery:** `http://localhost:8000`
- **Interactive API Docs (search, rename, manage):** `http://localhost:8000/docs`

## License

This project is released into the public domain under the [Unlicense](LICENSE).
