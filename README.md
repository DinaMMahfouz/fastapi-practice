# FastAPI Projects

A collection of small FastAPI, SQLite, and machine-learning projects built while learning API development in Python. Each folder is an independent application or focused experiment.

## Project catalog

| Project | What it demonstrates | Technologies | Entry point |
| --- | --- | --- | --- |
| [Student CRUD API](#student-crud-api) | In-memory CRUD endpoints with a browser interface | FastAPI, Pydantic, HTML, JavaScript | `main.py` |
| [BMI Calculator](bmi-calc/) | Validated BMI calculation API and simple frontend | FastAPI, Pydantic, HTML, JavaScript | `bmi-calc/BmiCalc.py` |
| [Student CRUD with SQLite](studentCRUD/) | Persistent student records and CRUD operations | FastAPI, SQLite, HTML, JavaScript | `studentCRUD/main.py` |
| [Student Performance Predictor](student_perfromance_predictions/) | Predicting a student's grade class with a saved ML model | FastAPI, pandas, PyCaret | `student_perfromance_predictions/Student_Performance.py` |
| [SQLite Fundamentals](usingdb/) | Creating, reading, updating, and deleting SQLite records | Python, SQLite | `usingdb/main.py` |

## Student CRUD API

The root application provides basic create, read, update, and delete endpoints for an in-memory student collection. `frontend.html` is a browser interface that calls the API.

Run it with:

```bash
uvicorn main:app --reload
```

Then open:

- Application API: <http://127.0.0.1:8000>
- Interactive documentation: <http://127.0.0.1:8000/docs>

## Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/DinaMMahfouz/fastapi.git
   cd fastapi
   ```

2. Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   ```

   Windows:

   ```powershell
   .\.venv\Scripts\Activate.ps1
   ```

   macOS or Linux:

   ```bash
   source .venv/bin/activate
   ```

3. Install the shared dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Follow the README in the relevant project folder.

## Repository structure

```text
.
├── main.py
├── frontend.html
├── bmi-calc/
├── studentCRUD/
├── student_perfromance_predictions/
├── usingdb/
└── requirements.txt
```

## Notes

- These applications are independent learning projects and are not intended to run as one service.
- SQLite database files and the student-performance dataset contain sample data.
- The student-performance application uses a saved PyCaret model and may require a Python version supported by the installed PyCaret release.

