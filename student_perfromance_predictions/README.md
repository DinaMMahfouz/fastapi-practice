# Student Performance Predictor

A machine-learning API that predicts a student's grade class from academic, demographic, and activity-related inputs.

## How it works

The application loads a saved PyCaret classification model, converts API query parameters into a pandas DataFrame, performs inference, and maps the predicted class to a letter grade.

## Inputs

- Age
- Weekly study time
- Absences
- GPA
- Gender and ethnicity
- Parental education and support
- Tutoring
- Extracurricular activities
- Sports, music, and volunteering

## Run

From this folder:

```bash
uvicorn Student_Performance:app --reload
```

Open <http://127.0.0.1:8000/docs> and use the `/predict` endpoint.

## Files

- `Student_Performance.py`: FastAPI inference service
- `Student_Performance.html`: browser interface
- `student_performance_model.pkl`: saved PyCaret model
- `Student_performance_data _.csv`: sample training data

## Model output

The endpoint returns the predicted letter grade and encoded class:

```json
{
  "Grade": "B",
  "GradeClass": 1
}
```

