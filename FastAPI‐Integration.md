# Using ALogin with FastAPI

You can use **ALogin** with APIs built using FastAPI.

FastAPI is a modern Python framework for building APIs.

---

## Example API

```python
from fastapi import FastAPI
from alogin import register, login

app = FastAPI()

@app.post("/register")
def register_user(email: str, password: str):
    register(email, password)
    return {"message": "User registered"}

@app.post("/login")
def login_user(email: str, password: str):
    if login(email, password):
        return {"message": "Login successful"}
    return {"message": "Invalid credentials"}
```

---

## Running the API

```bash
uvicorn main:app --reload
```

Open in browser:

```
http://127.0.0.1:8000/docs
```

FastAPI automatically creates interactive API documentation.
