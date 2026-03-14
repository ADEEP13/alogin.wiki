# Getting Started

This guide explains how to install and use **ALogin**.

---

## Requirements

* Python 3.7+
* pip

---

## Installation

Install the library from PyPI.

```bash
pip install alogin
```

---

## Basic Example

```python
from alogin import register, login

register("test@mail.com", "mypassword")

login("test@mail.com", "mypassword")
```

---

## How it Works

ALogin uses a **JSON file database** to store users.

When a user registers:

1. Email is checked for duplicates
2. Password is hashed
3. User data is saved in `user_db.json`

---

## Example user_db.json

```json
[
    {
        "email": "test@mail.com",
        "password": "hashed_password"
    }
]
```

---

## Next Step

Read the **Authentication Flow** page to understand how login works internally.
