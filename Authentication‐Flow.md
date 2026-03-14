# Authentication Flow

This page explains how authentication works in **ALogin**.

---

## Registration Process

When a user registers:

1. User enters email and password
2. System checks if email already exists
3. Password is hashed
4. User data is stored in the JSON database

Flow:

```
User Input → Email Check → Hash Password → Save User
```

---

## Login Process

When a user logs in:

1. Email is searched in the database
2. Stored hashed password is retrieved
3. Entered password is hashed
4. Both hashes are compared

Flow:

```
User Login → Find Email → Compare Hash → Login Success
```

---

## Why Password Hashing is Important

Passwords should never be stored in plain text.

Hashing protects user credentials even if the database is leaked.
