

### **1. What are common authentication methods supported by FastAPI?**

FastAPI is unopinionated and can support virtually any authentication method. However, its dependency injection system and security utilities make it particularly well-suited for several common patterns.

FastAPI provides tools and helpers in its `fastapi.security` module for these standard methods:

1.  **OAuth2**:
    *   This is the most common and robust framework for token-based authentication and authorization.
    *   FastAPI has excellent built-in support for several OAuth2 "flows," especially the **Password Flow** and **Bearer Tokens (JWTs)**.
    *   **Use Case**: Modern web and mobile applications where a user logs in with a username/password to get a short-lived token (`JWT`) that is used for subsequent requests.

2.  **API Keys**:
    *   A simpler method where a client provides a secret token in a specific location (header, query parameter, or cookie).
    *   FastAPI provides helpers like `APIKeyHeader`, `APIKeyQuery`, and `APIKeyCookie`.
    *   **Use Case**: Server-to-server communication, third-party integrations, or protecting internal APIs where a full user login system is not necessary.

3.  **HTTP Basic Authentication**:
    *   A simple scheme built into the HTTP protocol where the client sends a Base64-encoded `username:password` string in the `Authorization` header.
    *   Supported via `HTTPBasic` and `HTTPBasicCredentials`.
    *   **Use Case**: Very simple or internal APIs. It's less secure than token-based methods because the password is sent with every request.

4.  **HTTP Digest Authentication**:
    *   A more secure version of HTTP Basic that uses a hash of the password instead of sending it directly.
    *   Supported via `HTTPDigest`.
    *   **Use Case**: Rarely used in modern APIs but available if needed for legacy systems.

***

### **2. How do you implement OAuth2 with Password (Bearer) in FastAPI?**

Implementing the OAuth2 Password Flow with JWT Bearer tokens is a multi-step process, but FastAPI's tools make it very systematic.

**Prerequisites**: You need libraries for JWT handling and password hashing.
```bash
pip install python-jose[cryptography] "passlib[bcrypt]"
```

The implementation involves three main parts:

**Part 1: The `/token` Endpoint for Login**
This endpoint takes a username and password (in a form body) and returns a JWT token if the credentials are valid.

**Part 2: A Dependency to Get the Current User**
This is a reusable function that reads the JWT token from the `Authorization` header, decodes it, and fetches the corresponding user from the database. It will protect our endpoints.

**Part 3: A Protected Endpoint**
An endpoint (like `/users/me`) that uses the dependency from Part 2 to require a valid token.

Here is a simplified, conceptual example that combines these parts. In a real app, you would separate these into different files (e.g., `auth.py`, `schemas.py`, `main.py`).

```python
# Conceptual example
from datetime import datetime, timedelta
from typing import Optional

from fastapi import Depends, FastAPI, HTTPException, status
from fastapi.security import OAuth2PasswordBearer, OAuth2PasswordRequestForm
from jose import JWTError, jwt
from passlib.context import CryptContext
from pydantic import BaseModel

# --- Configuration and Setup ---
SECRET_KEY = "YOUR_SECRET_KEY"  # In a real app, load this from settings/env
ALGORITHM = "HS256"
ACCESS_TOKEN_EXPIRE_MINUTES = 30

# Password hashing
pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")

# OAuth2 scheme
oauth2_scheme = OAuth2PasswordBearer(tokenUrl="token")

app = FastAPI()

# --- Pydantic Models ---
class TokenData(BaseModel):
    username: Optional[str] = None

class User(BaseModel):
    username: str
    role: str

# --- Mock Database ---
fake_users_db = {
    "john.doe": {
        "username": "john.doe",
        "hashed_password": pwd_context.hash("secret"),
        "role": "user",
    },
    "jane.admin": {
        "username": "jane.admin",
        "hashed_password": pwd_context.hash("adminsecret"),
        "role": "admin",
    }
}

# --- Helper Functions ---
def get_user(username: str):
    if username in fake_users_db:
        return User(**fake_users_db[username])
    return None

def create_access_token(data: dict, expires_delta: Optional[timedelta] = None):
    to_encode = data.copy()
    if expires_delta:
        expire = datetime.utcnow() + expires_delta
    else:
        expire = datetime.utcnow() + timedelta(minutes=15)
    to_encode.update({"exp": expire})
    encoded_jwt = jwt.encode(to_encode, SECRET_KEY, algorithm=ALGORITHM)
    return encoded_jwt

# --- Part 2: Dependency to Get Current User ---
async def get_current_user(token: str = Depends(oauth2_scheme)) -> User:
    credentials_exception = HTTPException(
        status_code=status.HTTP_401_UNAUTHORIZED,
        detail="Could not validate credentials",
        headers={"WWW-Authenticate": "Bearer"},
    )
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
        username: str = payload.get("sub")
        if username is None:
            raise credentials_exception
        token_data = TokenData(username=username)
    except JWTError:
        raise credentials_exception
    
    user = get_user(username=token_data.username)
    if user is None:
        raise credentials_exception
    return user

# --- Part 1: Token Endpoint ---
@app.post("/token")
async def login_for_access_token(form_data: OAuth2PasswordRequestForm = Depends()):
    user = get_user(form_data.username)
    if not user or not pwd_context.verify(form_data.password, fake_users_db[user.username]["hashed_password"]):
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Incorrect username or password",
            headers={"WWW-Authenticate": "Bearer"},
        )
    access_token_expires = timedelta(minutes=ACCESS_TOKEN_EXPIRE_MINUTES)
    access_token = create_access_token(
        data={"sub": user.username}, expires_delta=access_token_expires
    )
    return {"access_token": access_token, "token_type": "bearer"}

# --- Part 3: Protected Endpoint ---
@app.get("/users/me")
async def read_users_me(current_user: User = Depends(get_current_user)):
    return current_user
```

***

### **3. What is the role of `OAuth2PasswordBearer` and `OAuth2PasswordRequestForm`?**

These are two helper classes provided by FastAPI that act as dependencies to simplify the implementation of the OAuth2 Password Flow.

**`OAuth2PasswordBearer`**:
*   **Role**: An "extractor" for the Bearer Token from the request.
*   **What it does**:
    1.  It is a callable class, so you use it with `Depends()`.
    2.  It looks for an `Authorization` header in the incoming request.
    3.  It checks if the header's value is in the format `Bearer <some_token>`.
    4.  If it finds a valid header, it extracts and returns just the `<some_token>` part.
    5.  If the header is missing or has the wrong format, it raises a `401 Unauthorized` error.
*   **Key Feature**: It integrates with the OpenAPI documentation. When you use it, FastAPI adds a global "Authorize" button to your `/docs` UI, allowing you to easily test protected endpoints. The `tokenUrl` parameter you provide tells the UI which endpoint to call to get a token.

**`OAuth2PasswordRequestForm`**:
*   **Role**: A "parser" for the login form data.
*   **What it does**:
    1.  It is also used with `Depends()`.
    2.  It specifically expects a form-data body (`application/x-www-form-urlencoded`) from the client.
    3.  It parses the body and provides the following attributes: `username`, `password`, `scopes` (a list of strings), and `grant_type` (a string).
*   **Benefit**: It saves you from having to manually declare each form field with `username: str = Form(...)`, `password: str = Form(...)`, etc. It enforces the structure required by the OAuth2 specification for a token request.

***

### **4. How can you use `Depends` for authentication dependencies?**

`Depends` is the core mechanism for integrating authentication into your endpoints. The pattern is to create a dependency function that contains all the logic for verifying a user's identity and then "depend" on it in your path operation functions.

**The Authentication Flow with `Depends`:**
1.  A request comes to a protected endpoint, like `read_users_me(current_user: User = Depends(get_current_user))`.
2.  FastAPI sees `Depends(get_current_user)` and executes the `get_current_user` function first.
3.  The `get_current_user` function itself has a dependency: `token: str = Depends(oauth2_scheme)`. FastAPI resolves this first, running `oauth2_scheme` to extract the token from the header.
4.  The extracted token is passed to `get_current_user` as the `token` argument.
5.  `get_current_user` then decodes and validates the token.
6.  If the token is invalid at any point, the dependency raises an `HTTPException(status_code=401)`, which immediately stops processing and sends a `401` response. The endpoint function (`read_users_me`) is never even called.
7.  If the token is valid, the dependency fetches the user from the database and `return`s the user object.
8.  FastAPI injects this returned user object into the `current_user` parameter of the `read_users_me` function.
9.  Finally, the `read_users_me` function executes with the fully authenticated user object.

This pattern makes your endpoint logic clean and declarative. The endpoint function can trust that if it runs, the `current_user` is valid and authenticated.

***

### **5. How do you secure endpoints using JWT tokens?**

Securing endpoints with JWT involves two distinct processes: **token creation** (at login) and **token validation** (at every protected request).

**1. Token Creation (Encoding):**
*   When a user successfully logs in, you create a JWT.
*   A JWT contains a **payload** (a dictionary of claims). The most important claims are:
    *   `sub` (Subject): A unique identifier for the user (e.g., user ID or username). This is how you know who the token belongs to.
    *   `exp` (Expiration Time): A timestamp indicating when the token becomes invalid. This is crucial for security to limit the lifetime of a token.
*   You encode this payload using a **secret key** and a **signing algorithm** (like HS256). Only your server knows the secret key.
*   The output is a long string: `header.payload.signature`. This is the access token you send to the client.

**2. Token Validation (Decoding) in a Dependency:**
*   For every request to a protected endpoint, the client must send the token in the `Authorization: Bearer <token>` header.
*   Your `get_current_user` dependency receives this token.
*   It decodes the token using the same **secret key** and **algorithm**.
    *   If the signature is invalid (token was tampered with or signed with the wrong key), the decoding will fail.
    *   If the token has expired (`exp` is in the past), the decoding will fail.
*   If decoding is successful, you extract the `sub` claim from the payload.
*   You use the `sub` (e.g., username) to look up the user in your database. This step is vital to ensure the user still exists and is active.
*   If the user is found, you return the user object. If not, you raise an exception.

By using this dependency on your endpoints, you are enforcing that only requests with a valid, unexpired, and correctly signed JWT belonging to an existing user can access them.

***

### **6. How do you implement password hashing securely?**

Storing user passwords in plaintext is a major security vulnerability. You must always store a **hash** of the password. FastAPI doesn't include a specific password hashing library, but the standard in the Python community is **Passlib**.

**Best Practices:**
1.  **Use a Strong, Adaptive Algorithm**: Use an algorithm like **Bcrypt**, **Scrypt**, or **Argon2**. These algorithms are slow by design (making brute-force attacks difficult) and have a configurable "work factor" (or "rounds") that you can increase over time as computers get faster.
2.  **Use a Salt**: A salt is a random string that is combined with the password before hashing. This ensures that even if two users have the same password, their stored hashes will be different. Passlib handles salting automatically.
3.  **Separate Hashing from Verifying**: Create two distinct utility functions.

**Implementation with `passlib`:**

First, create a `CryptContext` object. This object manages your hashing schemes.

```python
from passlib.context import CryptContext

# Create a CryptContext, specifying bcrypt as the default scheme.
# "auto" tells passlib to upgrade hashes if a user logs in with an old one.
pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")
```

**Function to Hash a Password (for user signup):**

```python
def get_password_hash(password: str) -> str:
    return pwd_context.hash(password)
```
You would call this function when a user creates an account and store the returned hash in your database.

**Function to Verify a Password (for user login):**

```python
def verify_password(plain_password: str, hashed_password: str) -> bool:
    return pwd_context.verify(plain_password, hashed_password)
```
You would call this function in your `/token` endpoint. `pwd_context.verify` will automatically extract the salt from the `hashed_password` and perform the correct comparison.

***

### **7. How do you restrict access to endpoints based on user roles or permissions?**

Role-Based Access Control (RBAC) is a common requirement that builds on top of authentication. Once you know *who* the user is (authentication), you need to decide *what* they are allowed to do (authorization).

The cleanest way to implement this in FastAPI is with **dependencies that depend on other dependencies**.

**Steps:**
1.  **Add a `role` field** to your user model (e.g., `"user"`, `"admin"`, `"editor"`).
2.  **Create a new dependency** for each role or permission you want to check. This new dependency will itself depend on `get_current_user`.
3.  The new dependency will inspect the `role` on the user object and raise an `HTTPException(status_code=403)` if the user does not have the required role.

**Example: An admin-only dependency.**

```python
# Assuming you have the `get_current_user` dependency from before
from fastapi import Depends, HTTPException, status

class User: # Your user model
    username: str
    role: str

async def get_current_user(token: str = Depends(oauth2_scheme)) -> User:
    # ... (same logic as before to get a user)
    # This function now returns a User object with a 'role' attribute
    pass

# The new dependency for checking admin role
async def require_admin_user(current_user: User = Depends(get_current_user)):
    if current_user.role != "admin":
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail="The user does not have administrative privileges"
        )
    return current_user

# Use the new dependency to protect an admin-only endpoint
@app.get("/admin/dashboard")
async def get_admin_dashboard(admin_user: User = Depends(require_admin_user)):
    return {"message": f"Welcome to the admin dashboard, {admin_user.username}!"}
```
Now, only users whose JWT corresponds to a user with the role `"admin"` can access the `/admin/dashboard` endpoint. A regular user would receive a `403 Forbidden` error. This pattern is clean, reusable, and keeps your endpoint logic free of authorization checks.