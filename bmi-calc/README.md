# BMI Calculator API

A small FastAPI application that calculates BMI from weight and height, validates input values, and returns both the numeric result and its category.

## Features

- Query-parameter validation with FastAPI
- Typed responses with Pydantic
- BMI categories: underweight, normal, overweight, and obese
- Browser frontend in `index.html`
- Interactive OpenAPI documentation

## Run

Because the folder name contains a hyphen, run the application from inside the project folder:

```bash
cd bmi-calc
uvicorn BmiCalc:app --reload
```

Open `index.html` in a browser and visit <http://127.0.0.1:8000/docs> for the API documentation.

## Example

```text
GET /bmi?weight=70&height=1.75
```

```json
{
  "bmi": 22.86,
  "message": "Normal weight"
}
```

## Additional exercise

`app.py` is a separate in-memory student CRUD exercise created while learning path parameters, query parameters, and Pydantic update models.
