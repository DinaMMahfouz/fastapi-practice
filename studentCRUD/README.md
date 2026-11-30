# Student CRUD API with SQLite

A FastAPI and SQLite application for managing student records through a REST API and browser interface.

## Features

- Creates the SQLite table automatically
- Lists all students
- Adds, updates, and deletes records
- Uses parameterized SQL queries
- Returns appropriate API errors for missing records and database failures
- Includes a browser interface in `frontend.html`

## Run

From this folder:

```bash
uvicorn main:app --reload
```

Open `frontend.html` in a browser or use <http://127.0.0.1:8000/docs>.

## API

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/` | List all students |
| `POST` | `/students/` | Add a student |
| `PUT` | `/students/{student_id}` | Update a student |
| `DELETE` | `/students/{student_id}` | Delete a student |

## Data

`school_database.db` is created beside the application on first run (it is git-ignored). The API creates the required table if it does not already exist.

`Train.py` is an experimental PyCaret training script retained as part of the learning history; the complete grade-prediction application is documented in [`student_perfromance_predictions`](../student_perfromance_predictions/).

