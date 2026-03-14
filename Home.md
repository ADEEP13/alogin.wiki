# ALogin Wiki

Welcome to the official documentation for **ALogin**.

ALogin is a lightweight Python authentication library designed to simplify **user registration and login systems**.
It is built for developers who want a simple authentication layer without heavy frameworks.

This library is currently in a **very early stage**, but the goal is to evolve it into a complete authentication solution.

---

## Features

* Simple user registration
* Secure password hashing
* Login authentication
* JSON based user storage
* Lightweight and easy to integrate
* Can be used with APIs and web apps

---

## Installation

```bash
pip install alogin
```

---

## Quick Example

```python
from alogin import register, login

# Register a user
register("user@email.com", "password123")

# Login user
login("user@email.com", "password123")
```

---

## Documentation

* Getting Started
* Authentication Flow
* API Reference
* FastAPI Integration
* Security Notes
* Examples
* Roadmap

---

## Project Status

This Python library is currently in a **very basic stage**.
The goal is to gradually improve it with more security features and integrations.

If you are interested in improving this project, contributions are welcome.
