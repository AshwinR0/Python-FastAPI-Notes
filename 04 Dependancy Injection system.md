

### **1. What is dependency injection in FastAPI?**

**Dependency Injection (DI)** is a design pattern where an object (in this case, your path operation function) receives other objects (its "dependencies") that it needs to do its job, rather than creating them itself.

In FastAPI, the DI system is a mechanism that allows you to declare dependencies for your endpoints in a simple and explicit way. FastAPI takes care of "injecting" these dependencies—which are often just functions—into your path operation function before it's executed.

**Key ideas behind FastAPI's DI:**

1.  **Code Reusability**: You can write a piece of logic once (e.g., getting the current authenticated user, creating a database session) and reuse it across multiple endpoints.
2.  **Separation of Concerns**: It cleanly separates business logic in your endpoint from other concerns like authentication, database management, or permission checks. Your endpoint function only has to worry about what to do with the data, not how to get it or how to authenticate the user.
3.  **Easy Testing**: It makes testing much easier because you can "override" or mock dependencies during tests. For example, you can replace a real database dependency with a fake one.
4.  **Automatic Documentation**: Dependencies are integrated with the OpenAPI schema, so your documentation can reflect requirements like authentication schemes.

A "dependency" in FastAPI is typically a function that can take parameters just like a path operation function (including other dependencies).

***

### **2. How do you define a dependency using the `Depends` function?**

You define a dependency by using `fastapi.Depends`. You add a parameter to your path operation function, and its "default" value is an instance of `Depends`, which takes the dependency function as its argument.

**Steps:**
1.  Import `Depends` from `fastapi`.
2.  Write a regular Python function that will act as your dependency (the "dependable").
3.  In your path operation function, declare a parameter and use `Depends(your_dependency_function)` as its value.

**Example:**

Let's create a simple dependency that provides common query parameters for pagination.

```python
from typing import Dict
from fastapi import Depends, FastAPI

app = FastAPI()

# 2. This is the dependency function ("dependable")
async def common_parameters(q: str | None = None, skip: int = 0, limit: int = 100):
    return {"q": q, "skip": skip, "limit": limit}

# 1, 3. The endpoint depends on common_parameters
@app.get("/items/")
async def read_items(commons: Dict = Depends(common_parameters)):
    return {"message": "Fetching items", "params": commons}

@app.get("/users/")
async def read_users(commons: Dict = Depends(common_parameters)):
    return {"message": "Fetching users", "params": commons}
```

In this example, before `read_items` or `read_users` is called, FastAPI will first call `common_parameters`. It will extract `q`, `skip`, and `limit` from the request's query parameters, then the dictionary returned by `common_parameters` is "injected" into the `commons` parameter of the endpoint function.

***

### **3. What are typical use cases of dependencies (e.g., database session, authentication)?**

Dependencies are extremely versatile and are used to handle cross-cutting concerns. Some of the most common use cases include:

1.  **Database Connection Management**:
    *   Creating a database session for a single request.
    *   Yielding the session to the endpoint.
    *   Ensuring the session is closed after the request is finished, even if an error occurred.

2.  **Authentication and Authorization**:
    *   Verifying credentials (e.g., a JWT token or an API key) from request headers.
    *   If invalid, raising an `HTTPException` immediately.
    *   If valid, fetching the current user's data from the database and providing it to the endpoint.

3.  **Reusable Parameter Logic**:
    *   As shown in the previous example, defining common but complex query parameters (e.g., for pagination, filtering, or sorting) in one place.

4.  **Permission Checks**:
    *   A dependency can check if the current user (provided by an authentication dependency) has the required permissions to access a specific endpoint (e.g., is an admin, is the owner of the resource).

5.  **Logging and Monitoring**:
    *   A dependency can log request details or metrics before the main business logic runs.

6.  **Fetching Shared Resources**:
    *   Getting a shared object, like a machine learning model or a connection to a caching service (e.g., Redis).

***

### **4. How can dependencies return values to endpoint functions?**

A dependency function provides a value to the path operation function by using the `return` statement (or `yield` for dependencies with cleanup logic).

Whatever value is returned by the dependency function will be passed as the argument for the parameter that declared the dependency.

**Flow of execution:**
1.  A request comes in for an endpoint.
2.  FastAPI looks at the endpoint's parameters.
3.  It sees a parameter like `db: Session = Depends(get_db)`.
4.  FastAPI calls the `get_db()` function.
5.  The `get_db()` function does its work and `return`s a database session object.
6.  FastAPI takes that returned session object and passes it to the `db` parameter of the endpoint function.
7.  Finally, FastAPI executes the body of the endpoint function.

**Example with a simple return:**

```python
from fastapi import Depends, FastAPI

app = FastAPI()

def get_current_user():
    # In a real app, this would decode a token and fetch a user from the DB
    return {"username": "john.doe", "email": "john.doe@example.com"}

@app.get("/users/me")
def read_current_user(current_user: dict = Depends(get_current_user)):
    # The 'current_user' parameter is populated by the return value of get_current_user
    return current_user
```

***

### **5. How do you apply dependencies globally or per-router?**

You can apply dependencies to a group of endpoints without having to add `Depends` to each function signature. This is useful for enforcing application-wide requirements like authentication.

*   **Globally (for the entire application)**: Pass a list of dependencies to the `FastAPI` instance.
*   **Per-router (for a group of related endpoints)**: Pass a list of dependencies to the `APIRouter` instance.

Dependencies applied this way are always executed, but their return values are **not** passed to the path operation function. Their purpose is to perform an action, like checking for an API key. If they need to provide a value, you still need to add a `Depends` in the endpoint signature.

**Example:**

```python
from fastapi import Depends, FastAPI, Header, HTTPException, APIRouter

async def verify_api_key(x_api_key: str = Header(...)):
    if x_api_key != "fake-super-secret-key":
        raise HTTPException(status_code=400, detail="X-API-Key header invalid")
    return x_api_key # The return value is not used by the endpoint

# Apply dependency to a router
router = APIRouter(
    prefix="/protected",
    dependencies=[Depends(verify_api_key)]
)

@router.get("/route1")
async def protected_route_1():
    return {"message": "You have access to protected route 1!"}

@router.get("/route2")
async def protected_route_2():
    return {"message": "You have access to protected route 2!"}

# You could also apply it globally:
# app = FastAPI(dependencies=[Depends(verify_api_key)])
app = FastAPI()
app.include_router(router)
```
Now, any request to `/protected/route1` or `/protected/route2` must include the correct `X-API-Key` header, or it will be rejected before the endpoint function even runs.

***

### **6. What’s the difference between `Depends` and `Security`?**

`Depends` and `Security` are very similar, but `Security` provides an additional benefit: it integrates with FastAPI's OpenAPI documentation to describe the security requirements of your API.

| Feature | `Depends` | `Security` |
| :--- | :--- | :--- |
| **Functionality** | A general-purpose dependency injector. It can be used for anything (DB, auth, etc.). | A subclass of `Depends` specifically for security-related dependencies (authentication, authorization). |
| **OpenAPI Integration** | Does not add any information about security schemes to the API documentation. | **Does add security scheme information**. It tells Swagger UI that an endpoint is protected and often adds the "Authorize" button to the UI, allowing users to enter their credentials (e.g., a token). |
| **Usage** | `Depends(my_dependency)` | `Security(my_dependency, scopes=["read", "write"])`. The optional `scopes` parameter allows for defining granular permissions (for OAuth2). |

You should use `Security` for any dependency that handles authentication or authorization to ensure your API documentation is accurate and interactive.

**Example with `Security`:**
```python
from fastapi import Depends, FastAPI, Security
from fastapi.security import OAuth2PasswordBearer

app = FastAPI()
oauth2_scheme = OAuth2PasswordBearer(tokenUrl="token")

# This dependency uses the security scheme
async def get_current_user(token: str = Security(oauth2_scheme)):
    # In a real app, you would validate the token and return the user
    return {"username": "user_from_token"}

@app.get("/users/me")
async def read_users_me(current_user: dict = Depends(get_current_user)):
    return current_user
```
In `/docs`, this will correctly show that the `/users/me` endpoint is protected by OAuth2.

***

### **7. How do you handle dependencies with cleanup logic (e.g., DB session closing)?**

For dependencies that need to perform a "tear-down" or cleanup action after the response has been sent (like closing a database connection or a file), you should use a `yield` statement instead of `return`.

This pattern works like a `try...finally` block:
1.  The code **before** the `yield` is executed before the endpoint runs.
2.  The `yield` provides the value to be injected.
3.  After the request is complete (even if an error occurred), the code **after** the `yield` is executed.

**Example for a database session:**

```python
from fastapi import Depends, FastAPI
from sqlalchemy.orm import Session
from .database import SessionLocal # Your DB session factory

app = FastAPI()

# The dependency with cleanup logic
def get_db():
    db = SessionLocal()
    try:
        yield db # 1. Provide the session
    finally:
        db.close() # 2. Close the session after the request is finished

@app.post("/items/")
def create_item(item_data: dict, db: Session = Depends(get_db)):
    # Use the 'db' session here to interact with the database
    # db.add(...)
    # db.commit()
    return {"message": "Item created", "data": item_data}
```
This is the standard, robust way to manage resources in FastAPI, guaranteeing that cleanup actions are always performed.

***

### **8. How can you use dependency overrides in testing?**

One of the most powerful features of the DI system is the ability to override dependencies during testing. This allows you to replace complex dependencies (like a real database or an external API client) with mock versions that are simple and predictable.

You do this using the `app.dependency_overrides` attribute. It's a dictionary where keys are the original dependency functions and values are the new, overriding functions.

**Example:**

Let's say we want to test an endpoint that depends on `get_current_user` without dealing with real tokens.

**`main.py` (Application code):**
```python
from fastapi import Depends, FastAPI

class User:
    def __init__(self, username: str):
        self.username = username

async def get_current_user() -> User:
    # This would normally validate a token and get a real user
    raise NotImplementedError("This should be overridden in tests")

app = FastAPI()

@app.get("/users/me")
async def read_users_me(current_user: User = Depends(get_current_user)):
    return {"username": current_user.username}
```

**`test_main.py` (Test code):**
```python
from fastapi.testclient import TestClient
from .main import app, get_current_user, User

client = TestClient(app)

# The mock dependency
def get_mock_current_user() -> User:
    return User(username="testuser")

# Override the original dependency with the mock one
app.dependency_overrides[get_current_user] = get_mock_current_user

def test_read_users_me():
    response = client.get("/users/me")
    assert response.status_code == 200
    assert response.json() == {"username": "testuser"}

# Clean up the override after tests if needed
app.dependency_overrides = {}
```This test runs completely independently, without needing a real user or authentication system, making it fast, reliable, and easy to write.