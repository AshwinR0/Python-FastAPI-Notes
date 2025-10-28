
### **1. How can you use WebSockets in FastAPI?**

WebSockets provide a persistent, full-duplex (bi-directional) communication channel over a single TCP connection. Unlike the standard HTTP request-response cycle, either the client or the server can send a message at any time. This is ideal for real-time applications.

FastAPI has first-class support for WebSockets.

**How to implement:**
1.  **Use the `@app.websocket()` decorator**: Instead of `@app.get()` or `@app.post()`, you define a WebSocket endpoint with its path.
2.  **Accept the connection**: The path operation function will receive a `WebSocket` object as an argument. The first thing you must do is call `await websocket.accept()`.
3.  **Communicate in a loop**: You typically enter a `while True` loop to listen for incoming messages and send messages back.
4.  **Receive and Send Data**: Use methods on the `WebSocket` object like:
    *   `await websocket.receive_text()` or `await websocket.receive_json()` to wait for a message.
    *   `await websocket.send_text()` or `await websocket.send_json()` to send a message.
5.  **Handle Disconnection**: When the client disconnects, `receive_...()` will raise a `WebSocketDisconnect` exception. You should catch this to perform cleanup and exit the loop gracefully. A `try...finally` block is also a great way to ensure cleanup logic (like `websocket.close()`) runs.

**Example: A simple chat echo endpoint**

```python
from fastapi import FastAPI, WebSocket, WebSocketDisconnect

app = FastAPI()

@app.websocket("/ws")
async def websocket_endpoint(websocket: WebSocket):
    # 1. Accept the connection
    await websocket.accept()
    try:
        # 3. Loop to receive and send messages
        while True:
            # 4. Wait for a message from the client
            data = await websocket.receive_text()
            
            # Process the message and send a response
            await websocket.send_text(f"Message text was: {data}")
            
    except WebSocketDisconnect:
        # 5. Handle the client disconnecting
        print("Client disconnected")
```

**Use Cases:**
*   Live chat applications.
*   Real-time notifications and alerts.
*   Live dashboards (e.g., for monitoring or financial data).
*   Collaborative editing tools (like Google Docs).

***

### **2. How do you handle streaming responses?**

A streaming response is a response where the server sends the body in chunks over time, instead of sending it all at once after buffering the entire content. This is extremely useful for large files or for sending real-time event streams.

FastAPI handles this using the `StreamingResponse` class.

**How to implement:**
1.  **Create a generator function**: This can be a regular generator (`def` with `yield`) or an async generator (`async def` with `yield`). This function will produce the chunks of data.
2.  **Return a `StreamingResponse`**: In your path operation function, return an instance of `StreamingResponse`. The first argument is your generator function (or an iterator). You should also specify the `media_type`.

**Example: Streaming a large CSV file line-by-line**

```python
import time
from fastapi import FastAPI
from fastapi.responses import StreamingResponse
import io

app = FastAPI()

def fake_csv_data_generator():
    """
    A generator that yields CSV rows one by one.
    This simulates reading from a large file or database without
    loading everything into memory.
    """
    yield "col1,col2,col3\n" # Header row
    for i in range(10):
        time.sleep(0.5) # Simulate work/delay
        yield f"data{i}-1,data{i}-2,data{i}-3\n"

@app.get("/stream-csv")
async def stream_csv():
    # Wrap the generator in StreamingResponse
    response = StreamingResponse(
        fake_csv_data_generator(),
        media_type="text/csv"
    )
    # Set a header to make the browser download the file
    response.headers["Content-Disposition"] = "attachment; filename=my_data.csv"
    return response
```

**Use Cases:**
*   Downloading large files (CSV, JSON, logs) that would consume too much memory to generate at once.
*   Server-Sent Events (SSE) for pushing real-time updates from the server to the client.
*   Streaming video or audio content.

***

### **3. What is `APIRouter.include_router()` used for?**

While `app.include_router()` is used to add a router to the main application, `APIRouter.include_router()` is used to create **nested routers**. It allows you to build a hierarchical structure of routes, which is invaluable for organizing very large and complex APIs.

**Why use it?**
Imagine you want to structure your API paths logically, like `/users/{user_id}/orders/{order_id}`. This implies that orders are a sub-resource of users. Nesting routers allows you to reflect this structure in your code.

**How it works:**
1.  You create a "child" router (e.g., for orders).
2.  You create a "parent" router (e.g., for users).
3.  You use `parent_router.include_router(child_router, ...)` to attach the child routes under a specific path of the parent.

**Example:**

**`routers/orders.py` (The child router)**
```python
from fastapi import APIRouter

router = APIRouter()

@router.get("/")
async def get_user_orders():
    # This path is now relative to where the router is included
    return {"message": "Listing all orders for a specific user"}

@router.get("/{order_id}")
async def get_user_order(order_id: int):
    return {"message": f"Details for order {order_id}"}
```

**`routers/users.py` (The parent router)**
```python
from fastapi import APIRouter
from . import orders  # Import the child router

router = APIRouter()

@router.get("/")
async def get_users():
    return {"message": "Listing all users"}

# Nest the orders router under the user path
router.include_router(orders.router, prefix="/{user_id}/orders", tags=["User Orders"])
```

**`main.py`**
```python
from fastapi import FastAPI
from .routers import users

app = FastAPI()
app.include_router(users.router, prefix="/users")
```

**Final URL Structure:**
*   `GET /users/`
*   `GET /users/{user_id}/orders/`
*   `GET /users/{user_id}/orders/{order_id}`

This keeps the code for users and orders completely separate and logically organized.

***

### **4. How do you use environment variables and configuration management?**

Hardcoding configuration (like database URLs, secret keys, or API credentials) directly into your code is a major security risk and bad practice. The standard solution is to use environment variables, which are managed separately for different environments (development, staging, production).

The **best way** to handle this in FastAPI is by using **Pydantic's `BaseSettings`**.

**How it works:**
1.  **Create a Settings Model**: Define a class that inherits from `pydantic.BaseSettings`. Declare your configuration variables as attributes with type hints.
2.  **Automatic Environment Loading**: Pydantic will automatically try to read the value for each attribute from an environment variable of the same name (case-insensitively).
3.  **Support for `.env` files**: For local development, you can create a `.env` file. If you install `python-dotenv` (`pip install python-dotenv`), Pydantic will automatically load variables from this file.

**Example:**

**`.env` file (for local development, do not commit to git)**
```
DATABASE_URL=postgresql://user:password@localhost/devdb
SECRET_KEY=a-super-secret-key-for-dev
ENVIRONMENT=development```

**`config.py`**
```python
from pydantic import BaseSettings
from functools import lru_cache

class Settings(BaseSettings):
    database_url: str
    secret_key: str
    environment: str = "production" # A default value

    class Config:
        env_file = ".env" # Specify the env file to load

# Use lru_cache to create a singleton-like instance of Settings.
# This ensures the settings are read from the environment only once.
@lru_cache()
def get_settings():
    return Settings()
```

**`main.py` (How to use it)**
```python
from fastapi import Depends, FastAPI
from . import config

app = FastAPI()

# Use it in a dependency
def get_db_url(settings: config.Settings = Depends(config.get_settings)):
    return settings.database_url

@app.get("/info")
def get_app_info(settings: config.Settings = Depends(config.get_settings)):
    return {
        "environment": settings.environment,
        "database": settings.database_url,
    }
```
This approach provides a robust, type-safe, and testable way to manage all your application's configuration.

***

### **5. What’s the role of `Depends` in complex layered architectures?**

In a simple application, `Depends` might be used for a single purpose, like getting a database session. In a complex application, its true power emerges: building a **dependency graph** that creates clean, layered, and reusable logic.

A dependency can itself depend on other dependencies. FastAPI resolves this entire graph for each request, ensuring that each layer has what it needs.

**Example of a Layered Architecture:**
Imagine an endpoint that needs to operate on a resource, but only if the user is authenticated, is an admin, and the resource belongs to their organization.

**Layer 1: Authentication (Get User)**
```python
async def get_current_user(token: str = Depends(oauth2_scheme)) -> User:
    # ... logic to decode token and fetch user from DB ...
    return user
```

**Layer 2: Authorization (Check Role)**
This layer *depends* on Layer 1.
```python
async def require_admin_privileges(
    current_user: User = Depends(get_current_user)
) -> User:
    if current_user.role != "admin":
        raise HTTPException(status_code=403, detail="Requires admin privileges")
    return current_user
```

**Layer 3: Resource Fetching with Permissions**
This layer *depends* on Layer 2 (which in turn depends on Layer 1).
```python
async def get_company_report(
    report_id: int, 
    admin_user: User = Depends(require_admin_privileges),
    db: Session = Depends(get_db)
) -> Report:
    report = db.query(Report).filter(Report.id == report_id).first()
    if not report or report.company_id != admin_user.company_id:
        raise HTTPException(status_code=404, detail="Report not found or not in your company")
    return report
```

**The Endpoint (The final layer)**
The endpoint only needs to depend on the highest-level dependency it requires. FastAPI handles resolving the entire chain.
```python
@app.get("/reports/{report_id}")
async def read_report(report: Report = Depends(get_company_report)):
    # If this code is reached, we know the user is an admin
    # and the report exists and belongs to their company.
    return report
```

**Benefits of this approach:**
*   **Highly Reusable**: `get_current_user` can be used by dozens of endpoints. `require_admin_privileges` can be reused for all admin actions.
*   **Separation of Concerns**: The endpoint's logic is clean and focused. It doesn't need to be cluttered with authentication or authorization checks.
*   **Testability**: Each layer can be mocked and tested independently. You can test `require_admin_privileges` by providing a mock user, and you can test the endpoint by providing a mock report.