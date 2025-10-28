

### **1. How do you return custom responses (e.g., `JSONResponse`, `HTMLResponse`)?**

While FastAPI defaults to returning JSON, you can return other types of content by using specific `Response` subclasses from `fastapi.responses`. You simply create an instance of the desired response class and return it from your path operation function.

**`JSONResponse`**:
Used to return a JSON response. FastAPI uses this internally, but you might use it directly to set custom headers or a dynamic status code.

```python
from fastapi import FastAPI, status
from fastapi.responses import JSONResponse

app = FastAPI()

@app.get("/items/{item_id}")
async def read_item(item_id: str):
    if item_id == "foo":
        return JSONResponse(
            status_code=status.HTTP_200_OK,
            content={"message": "Here is your item!"},
            headers={"X-Custom-Header": "Item Found"}
        )
    return JSONResponse(
        status_code=status.HTTP_404_NOT_FOUND,
        content={"message": "Item not found"}
    )
```

**`HTMLResponse`**:
Used to return HTML content. The browser will render it as a webpage.

```python
from fastapi import FastAPI
from fastapi.responses import HTMLResponse

app = FastAPI()

@app.get("/", response_class=HTMLResponse)
async def read_root():
    html_content = """
    <html>
        <head>
            <title>My FastAPI App</title>
        </head>
        <body>
            <h1>Hello, World!</h1>
        </body>
    </html>
    """
    return HTMLResponse(content=html_content, status_code=200)
```
Other useful response types include `PlainTextResponse`, `RedirectResponse`, `StreamingResponse`, and `FileResponse`.

***

### **2. What is the `Response` class used for in FastAPI?**

The `fastapi.Response` class is the base class for all responses. It provides the core functionality for an HTTP response, including `content`, `status_code`, `headers`, and `media_type`.

You can use it in two main ways:

1.  **As a Return Type**: You can instantiate `Response` directly to create a custom response with a specific media type that might not have a dedicated subclass.

    ```python
    from fastapi import FastAPI, Response

    app = FastAPI()

    @app.get("/legacy-data")
    def get_legacy_data():
        xml_content = "<data><item>Value</item></data>"
        return Response(content=xml_content, media_type="application/xml")
    ```

2.  **As a Dependency**: You can have FastAPI inject the `Response` object as a parameter into your path operation function. This allows you to manipulate the response (e.g., set cookies or headers) while still returning a regular dictionary or Pydantic model, which FastAPI will then place into that `Response` object.

    ```python
    from fastapi import FastAPI, Response

    app = FastAPI()

    @app.post("/login")
    def login(response: Response):
        response.set_cookie(key="session_token", value="abc123xyz")
        return {"message": "Login successful"}
    ```

***

### **3. How can you set custom headers or status codes in a response?**

FastAPI offers several flexible ways to do this, depending on whether the value is static or dynamic.

1.  **Static Status Code (in Decorator)**:
    If an endpoint *always* returns a specific status code on success, set it in the decorator using the `status_code` argument. This is the cleanest and most common method.

    ```python
    from fastapi import FastAPI, status

    app = FastAPI()

    @app.post("/items", status_code=status.HTTP_201_CREATED)
    def create_item():
        return {"message": "Item created"}
    ```

2.  **Dynamic Status Code (using `Response` parameter)**:
    If the status code depends on the logic inside your function, inject the `Response` object and set its `status_code` attribute.

    ```python
    from fastapi import FastAPI, Response, status

    app = FastAPI()
    items_db = {"item1": "Apple"}

    @app.get("/items/{item_id}")
    def get_item(item_id: str, response: Response):
        if item_id not in items_db:
            response.status_code = status.HTTP_404_NOT_FOUND
            return {"detail": "Not Found"}
        return items_db[item_id]
    ```

3.  **Returning a `Response` Subclass**:
    You can directly return a `JSONResponse` or other response object, specifying the `status_code` and `headers` in its constructor. This gives you full control.

    ```python
    from fastapi.responses import JSONResponse

    @app.get("/data")
    def get_data():
        return JSONResponse(
            content={"data": [1, 2, 3]},
            headers={"X-Data-Source": "Live-DB"}
        )
    ```

***

### **4. How do you handle exceptions globally in FastAPI?**

You handle exceptions globally using **exception handlers**. An exception handler is a function that catches a specific type of exception raised anywhere in your application and converts it into an HTTP response.

You define them using the `@app.exception_handler(ExceptionType)` decorator. This is the perfect way to catch unexpected server errors (like `ValueError` or database connection errors) and return a clean, standardized `500 Internal Server Error` response instead of crashing.

**Example: Catching all `ValueError` exceptions.**

```python
from fastapi import FastAPI, Request, status
from fastapi.responses import JSONResponse

app = FastAPI()

@app.exception_handler(ValueError)
async def value_error_exception_handler(request: Request, exc: ValueError):
    # 'exc' is the ValueError instance that was raised
    return JSONResponse(
        status_code=status.HTTP_400_BAD_REQUEST,
        content={"message": f"Oops! Invalid value provided: {str(exc)}"},
    )

@app.get("/divide/{dividend}/{divisor}")
async def divide(dividend: int, divisor: int):
    if divisor == 0:
        # This will be caught by the handler above
        raise ValueError("Cannot divide by zero")
    return {"result": dividend / divisor}
```

***

### **5. What is `HTTPException`, and when do you use it?**

`fastapi.HTTPException` is a special exception class that you can raise at any point in your code (including in dependencies) to immediately stop processing a request and send a specific HTTP error response to the client.

**When to use it:**
You should raise `HTTPException` for all **expected client-side errors**. These are situations where the client sends a request that is invalid or for which they don't have permission.

Common examples include:
*   `status_code=404`: An item requested by an ID was not found.
*   `status_code=400`: The input data is logically incorrect (e.g., start date is after end date).
*   `status_code=403`: The user is authenticated but does not have permission to perform an action.
*   `status_code=401`: The user is not authenticated or provided invalid credentials.

**Example:**

```python
from fastapi import FastAPI, HTTPException, status

app = FastAPI()
items_db = {"item1": "Apple"}

@app.get("/items/{item_id}")
async def get_item(item_id: str):
    if item_id not in items_db:
        # This stops execution and sends a 404 response
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail=f"Item with ID '{item_id}' not found",
            headers={"X-Error-Source": "Database"},
        )
    return items_db[item_id]
```

***

### **6. How can you define custom exception handlers?**

You can define handlers for your own custom exception classes. This is a great practice for cleaning up your business logic by separating error handling from the main code flow.

**Steps:**
1.  Define your own custom exception class (e.g., inheriting from `Exception`).
2.  Write a handler function decorated with `@app.exception_handler(YourCustomException)`.
3.  Raise `YourCustomException` from your business logic where appropriate.

**Example:**

```python
from fastapi import FastAPI, Request
from fastapi.responses import JSONResponse

# 1. Define a custom exception
class UnicornNotFoundException(Exception):
    def __init__(self, name: str):
        self.name = name

app = FastAPI()

# 2. Define the handler for the custom exception
@app.exception_handler(UnicornNotFoundException)
async def unicorn_not_found_handler(request: Request, exc: UnicornNotFoundException):
    return JSONResponse(
        status_code=404,
        content={"message": f"Oops! The unicorn named '{exc.name}' could not be found."}
    )

@app.get("/unicorns/{name}")
async def find_unicorn(name: str):
    if name == "sparkles":
        return {"name": "sparkles", "color": "rainbow"}
    # 3. Raise the custom exception
    raise UnicornNotFoundException(name=name)
```
This keeps the endpoint logic (`find_unicorn`) clean and focused, while the handler is responsible for formatting the error response.

***

### **7. How do you return standardized error responses?**

Returning consistent error formats is crucial for a good API. The best way to achieve this is by combining global exception handlers with Pydantic models.

1.  **Define a Pydantic model for your error schema.**
2.  **Create a global exception handler for `Exception`** to catch any unhandled server errors.
3.  **In your handlers, return a `JSONResponse`** whose content is a dictionary created from your Pydantic error model.

**Example:**

```python
from fastapi import FastAPI, Request, status
from fastapi.responses import JSONResponse
from pydantic import BaseModel

# 1. Define a standard error model
class ErrorDetail(BaseModel):
    code: str
    message: str

class ErrorResponse(BaseModel):
    error: ErrorDetail

app = FastAPI()

# 2. Create a handler for unexpected errors
@app.exception_handler(Exception)
async def generic_exception_handler(request: Request, exc: Exception):
    error_content = ErrorResponse(
        error=ErrorDetail(code="INTERNAL_SERVER_ERROR", message="An unexpected error occurred.")
    ).dict()
    return JSONResponse(
        status_code=status.HTTP_500_INTERNAL_SERVER_ERROR,
        content=error_content
    )
```
Now, any unexpected error in your application will result in a standardized JSON response like this:
```json
{
  "error": {
    "code": "INTERNAL_SERVER_ERROR",
    "message": "An unexpected error occurred."
  }
}
```

***

### **8. What is the difference between raising `HTTPException` and returning an error dict?**

This is a critical distinction for correct API behavior. **You should almost always raise `HTTPException` for client errors.**

| Aspect | `raise HTTPException(...)` | `return {"error": "..."}` |
| :--- | :--- | :--- |
| **Status Code** | **Correct**. It sends the appropriate HTTP error status code (e.g., 404, 403) you specify. | **Incorrect**. By default, it sends a `200 OK` status code, which tells the client that the request was successful, even though it failed. This is misleading. |
| **Execution Flow** | **Stops immediately**. The function execution is terminated, and the response is sent. This is safe and efficient. | **Continues**. You must have a `return` statement. It's easy to make a mistake and have code continue running after an error condition is met. |
| **Client Interpretation** | **Clear**. HTTP clients and monitoring tools correctly identify it as an error based on the status code. | **Ambiguous**. A client must inspect the JSON body to determine if an error occurred, violating standard HTTP conventions. |
| **Framework Integration** | **Deep**. FastAPI's systems, including middleware and OpenAPI documentation, are designed to work with `HTTPException`. | **None**. It's just returning data. The framework treats it as a successful operation. |
| **When to Use** | For all **expected client-side errors** (Not Found, Bad Request, Forbidden, etc.). | **Almost never**. The only valid (but still not recommended) case is if you manually set the response status code before returning the dictionary. Raising `HTTPException` is always cleaner and safer. |