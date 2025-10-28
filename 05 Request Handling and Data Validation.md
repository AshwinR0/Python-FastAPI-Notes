

### **1. How can you receive form data in FastAPI?**

To receive form data (with a `Content-Type` of `application/x-www-form-urlencoded`), you cannot use Pydantic models. Instead, you must explicitly declare the form fields using the `Form` function from `fastapi`.

**Prerequisites:**
You first need to install `python-multipart`, as FastAPI uses it behind the scenes to parse form data.
```bash
pip install python-multipart
```

**Implementation:**
1.  Import `Form` from `fastapi`.
2.  In your path operation function (usually for a `POST` request), declare parameters for each form field.
3.  Use `Form(...)` as the default value for these parameters. The `...` (ellipsis) indicates that the field is required.

**Example:**

```python
from fastapi import FastAPI, Form

app = FastAPI()

@app.post("/login/")
async def login(username: str = Form(...), password: str = Form(...)):
    """
    Receives 'username' and 'password' from a form submission.
    """
    print(f"Username: {username}, Password: {password}")
    return {"username": username}
```

When a client sends a request to `/login/`, FastAPI will look for the `username` and `password` fields in the form body, validate them as strings, and pass them to the `login` function.

***

### **2. How can you handle file uploads?**

File uploads are also handled using form data, but with a `Content-Type` of `multipart/form-data`. Similar to form fields, you need `python-multipart` installed.

FastAPI provides two ways to handle uploaded files:
1.  **As bytes**: Using `bytes = File(...)`. This reads the entire file into memory, which is only suitable for very small files.
2.  **As an `UploadFile` object**: Using `file: UploadFile`. This is the **recommended** approach as it handles large files efficiently by streaming them to disk if they exceed a certain size.

**Example (Recommended Approach):**

```python
from fastapi import FastAPI, File, UploadFile

app = FastAPI()

@app.post("/uploadfile/")
async def create_upload_file(file: UploadFile):
    """
    Receives a file upload and saves it to disk.
    """
    # You can access metadata like filename and content type
    print(f"Filename: {file.filename}")
    print(f"Content-Type: {file.content_type}")

    # Use await to read the file content asynchronously
    contents = await file.read()

    # Example of saving the file
    with open(f"uploaded_{file.filename}", "wb") as f:
        f.write(contents)

    return {"filename": file.filename, "content_type": file.content_type}
```
You can also upload a file and form fields in the same request.

***

### **3. How do you use the `Form`, `File`, and `UploadFile` classes?**

These three are used as parameter declarations in your path operation function to instruct FastAPI on how to parse a `multipart/form-data` body.

*   **`Form`**:
    *   **Purpose**: To declare a regular form field (e.g., a text input).
    *   **Usage**: Used as a default value for a parameter. The parameter's type hint defines the expected data type (e.g., `str`, `int`).
    *   **Example**: `username: str = Form(...)`

*   **`File`**:
    *   **Purpose**: To declare a file upload where the entire content will be read into memory as `bytes`.
    *   **Usage**: Used as a default value for a parameter that is type-hinted as `bytes`.
    *   **Example**: `file_bytes: bytes = File(...)`

*   **`UploadFile`**:
    *   **Purpose**: To declare a file upload in the most efficient way. It gives you a file-like object.
    *   **Usage**: Used as the **type hint** for the parameter. You don't need to assign it as a default value.
    *   **Example**: `uploaded_file: UploadFile`

**Example combining all three:**

```python
from typing import Optional
from fastapi import FastAPI, File, Form, UploadFile

app = FastAPI()

@app.post("/upload/item/")
async def upload_item(
    item_id: int = Form(...),
    description: Optional[str] = Form(None),
    image: UploadFile = File(...) # Using File() here is also valid for metadata
):
    return {
        "item_id": item_id,
        "description": description,
        "image_filename": image.filename,
    }
```

***

### **4. What’s the difference between `File` and `UploadFile`?**

While both are used for file uploads, they handle the file data very differently. `UploadFile` is almost always the better choice.

| Feature | `bytes = File(...)` | `file: UploadFile` |
| :--- | :--- | :--- |
| **Data Type** | The parameter in your function receives the raw file content as a `bytes` object. | The parameter receives an instance of the `UploadFile` class. |
| **Memory Usage** | **High**. The entire file is read into RAM. This can easily crash your server if multiple large files are uploaded. | **Efficient**. It's a "spooled" file. Small files are kept in memory, but files larger than a certain threshold are streamed directly to a temporary file on disk. |
| **Metadata** | **None**. You only get the raw bytes. You cannot access the original filename or `Content-Type`. | **Rich**. The `UploadFile` object contains useful metadata like `file.filename` and `file.content_type`. |
| **Interface** | Just a `bytes` object with standard byte methods. | A file-like object with asynchronous methods (`.read()`, `.write()`, `.seek()`, `.close()`) that integrate well with async code. |
| **Use Case** | Only for very small files where you are certain memory will not be an issue. | The **recommended and standard** way for all file uploads in FastAPI, regardless of size. |

***

### **5. How can you handle headers and cookies in FastAPI?**

FastAPI provides `Header` and `Cookie` "extractor" functions that work just like `Path`, `Query`, and `Form`.

**Handling Headers:**
Use `Header(...)` to declare a required header. FastAPI automatically converts variable names with underscores (`_`) into header names with hyphens (`-`).

```python
from typing import Optional
from fastapi import FastAPI, Header

app = FastAPI()

@app.get("/headers/")
def read_headers(user_agent: str = Header(...), x_custom_token: Optional[str] = Header(None)):
    # The 'user_agent' variable will be populated from the 'User-Agent' header.
    # The 'x_custom_token' variable will be populated from the 'X-Custom-Token' header.
    return {"User-Agent": user_agent, "X-Custom-Token": x_custom_token}
```

**Handling Cookies:**
Use `Cookie(...)` to extract the value of a specific cookie.

```python
from typing import Optional
from fastapi import FastAPI, Cookie

app = FastAPI()

@app.get("/cookies/")
def read_cookies(session_id: Optional[str] = Cookie(None)):
    # The 'session_id' variable will be populated from the 'session_id' cookie.
    return {"session_id": session_id}
```
To *set* a cookie, you need to use the `Response` object (see next question).

***

### **6. What is the use of `Request` and `Response` objects from fastapi?**

While FastAPI's declarative syntax handles most use cases, sometimes you need direct access to the underlying `Request` and `Response` objects from Starlette.

**`Request` Object:**
You can get the full request object by type-hinting a parameter in your endpoint.
*   **Purpose**: To access request information that is not available through simple parameters.
*   **Use Cases**:
    *   Getting the client's IP address and port: `request.client.host`.
    *   Reading the raw request body: `await request.body()`.
    *   Iterating through all headers or query parameters.
    *   Checking the request method or URL path.

**`Response` Object:**
You can either return a `Response` (or its subclasses like `JSONResponse`, `HTMLResponse`) or have it injected as a parameter to modify it.
*   **Purpose**: To have fine-grained control over the outgoing response.
*   **Use Cases**:
    *   **Setting custom headers**: `response.headers["X-My-Header"] = "value"`.
    *   **Setting cookies**: `response.set_cookie(key="session_id", value="some-session")`.
    *   Changing the status code dynamically.
    *   Returning non-JSON content like HTML, XML, or streaming data.

**Example of setting a cookie with `Response`:**
```python
from fastapi import FastAPI, Response

app = FastAPI()

@app.post("/session/")
def create_session(response: Response):
    response.set_cookie(key="session_id", value="fake-session-id", httponly=True)
    return {"message": "Session cookie set"}
```

***

### **7. How can you use middlewares in FastAPI?**

Middleware is a function that processes every request on its way in and every response on its way out. It's a powerful way to add cross-cutting concerns to your entire application.

You define middleware in FastAPI using the `@app.middleware("http")` decorator on an `async` function.

**The middleware function must:**
1.  Accept `request: Request` and `call_next` as arguments.
2.  `await call_next(request)` to pass the request to the actual path operation.
3.  The value returned by `call_next` is the `response`.
4.  Return the `response` object.

**Example: Adding a custom `X-Process-Time` header to all responses.**

```python
import time
from fastapi import FastAPI, Request

app = FastAPI()

@app.middleware("http")
async def add_process_time_header(request: Request, call_next):
    start_time = time.time()
    
    # Process the request and get the response
    response = await call_next(request)
    
    process_time = time.time() - start_time
    # Add the custom header to the response
    response.headers["X-Process-Time"] = str(process_time)
    
    return response

@app.get("/")
async def root():
    return {"message": "Hello World"}
```
FastAPI also includes pre-built middleware for common tasks, such as `CORSMiddleware` for handling Cross-Origin Resource Sharing.

***

### **8. How do you handle JSON payloads and response serialization?**

This is a core strength of FastAPI, powered by Pydantic.

**Handling JSON Payloads (Deserialization):**
*   **How**: You define a Pydantic `BaseModel` that describes the expected JSON structure. Then, you use that model as a type hint for a parameter in your path operation function.
*   **What it does**: FastAPI automatically:
    1.  Reads the raw JSON body from the request.
    2.  Parses it.
    3.  Validates its structure and data types against your Pydantic model.
    4.  If invalid, it returns a `422 Unprocessable Entity` error with details.
    5.  If valid, it creates a Python object instance of your model and passes it to your function.

**Example:** See the Pydantic section on defining a request model.

**Handling Response Serialization:**
*   **How**: You return a Pydantic model, a dictionary, a list, or other JSON-compatible data from your path operation function. For more control, you use the `response_model` argument in the decorator.
*   **What it does**: FastAPI automatically:
    1.  Takes the Python object you return.
    2.  If `response_model` is set, it validates and filters the object against that model's schema. This prevents accidental data leaks.
    3.  Converts the object into a JSON-formatted string.
    4.  Sends it back in an HTTP response with the `Content-Type` header set to `application/json`.
    5.  It intelligently handles the serialization of complex data types like `datetime`, `UUID`, etc., into standard string formats.