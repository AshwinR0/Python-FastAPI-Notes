### **1. What is FastAPI, and why is it called “Fast”?**

FastAPI is a modern, high-performance web framework for building APIs with Python 3.7+ based on standard Python type hints.

It is called **"Fast"** for two distinct reasons:

1.  **Fast to Run (High Performance)**: FastAPI is built on top of **Starlette** (for the web parts) and **Pydantic** (for the data parts). Starlette is a lightweight ASGI (Asynchronous Server Gateway Interface) framework, which allows FastAPI to handle requests asynchronously. This means it can manage multiple I/O-bound operations (like network requests or database calls) concurrently without getting blocked. This architecture gives it performance on par with high-speed frameworks in NodeJS and Go.

2.  **Fast to Code (High Productivity)**: The framework is designed to significantly increase development speed. It leverages modern Python features, especially **type hints**. By using type hints, developers get:
    *   **Excellent editor support** (autocompletion everywhere).
    *   **Automatic data validation**, serialization (conversion), and documentation.
    *   **Reduced boilerplate code**, which minimizes common errors and debugging time.

***

### **2. How is FastAPI different from Flask or Django REST Framework?**

FastAPI, Flask, and Django REST Framework (DRF) serve similar purposes but have fundamental differences in philosophy and features.

Here is a summary of the key differences:

| Feature | FastAPI | Flask | Django REST Framework (DRF) |
| :--- | :--- | :--- | :--- |
| **Core Philosophy** | A modern, high-performance API framework focused on speed, type safety, and automatic documentation. | A minimalist and flexible micro-framework. It provides the basics and lets the developer choose all other components. | A powerful and "batteries-included" toolkit built on top of the full-stack Django framework for building web APIs. |
| **Asynchronous** | Native support for `async`/`await`, making it ideal for high-concurrency and I/O-bound applications. | Traditionally synchronous (WSGI). Asynchronous support is possible but is not as seamlessly integrated as in FastAPI. | Historically a synchronous framework. Asynchronous support has been added in recent versions but is still evolving. |
| **Data Validation** | Built-in and automatic, powered by **Pydantic** using Python type hints. Provides clear validation errors out of the box. | Requires external libraries (like Marshmallow or Pydantic) to be manually integrated for data validation. | Handled by its own powerful **Serializers** class, which is tightly coupled with Django's models and forms. |
| **API Docs** | Automatic, interactive API documentation (Swagger UI & ReDoc) is generated out-of-the-box. | Requires extensions (like Flask-Swagger or Flasgger) to generate API documentation. | Provides a browsable API, which is a great feature, and can be extended for OpenAPI/Swagger docs with additional packages. |
| **Performance** | One of the fastest Python frameworks due to its ASGI nature and use of Starlette and Pydantic. | Good performance, but generally slower than FastAPI for I/O-bound tasks due to its synchronous nature. | Performance is good but can be slower than FastAPI, especially in high-concurrency scenarios. |
| **Dependencies** | Has a powerful and easy-to-use dependency injection system that makes code more modular and easier to test. | No built-in dependency injection system. | Does not have a formal dependency injection system in the same way as FastAPI. |

***

### **3. What are the key features of FastAPI?**

FastAPI is packed with modern features designed for efficient API development:

*   **High Performance**: It is one of the fastest Python frameworks available, rivaling NodeJS and Go in performance benchmarks.
*   **Automatic Interactive Documentation**: It automatically generates API documentation based on the OpenAPI standard, providing two interactive UIs: **Swagger UI** and **ReDoc**.
*   **Data Validation and Serialization**: Leverages **Pydantic** and Python type hints to validate incoming request data and serialize outgoing response data automatically. This catches errors early and ensures data consistency.
*   **Asynchronous Support**: Natively supports `async` and `await`, allowing for non-blocking code that can handle many concurrent requests efficiently.
*   **Dependency Injection**: A powerful and easy-to-use dependency injection system helps manage dependencies, share logic (e.g., database connections), and makes code highly modular and testable.
*   **Type Hinting and Editor Support**: The use of standard Python type hints provides excellent editor support, including autocompletion and type-checking, which improves developer productivity.
*   **Security Features**: Includes tools for authentication and authorization, with built-in support for standards like OAuth2 with JWT tokens and HTTP Basic Auth.
*   **Standards-Based**: Fully compatible with open standards for APIs like **OpenAPI** (formerly Swagger) and **JSON Schema**.

***

### **4. How do you create a simple FastAPI application?**

Creating a "Hello, World!" application in FastAPI is very simple.

**Step 1: Install FastAPI and an ASGI server like Uvicorn.**

```bash
pip install fastapi "uvicorn[standard]"
```

**Step 2: Create a Python file (e.g., `main.py`).**

In this file, you import `FastAPI`, create an instance of the application, and define a path operation using a decorator.

```python
# main.py
from fastapi import FastAPI

# 1. Create an instance of the FastAPI class
app = FastAPI()

# 2. Define a path operation decorator
@app.get("/")
def read_root():
    # 3. Return the response
    return {"Hello": "World"}
```

*   `@app.get("/")`: This decorator tells FastAPI that the function below it is responsible for handling `GET` requests to the root path (`/`).
*   The function returns a dictionary, which FastAPI automatically converts into a JSON response.

**Step 3: Run the application.**
You can run the application using the Uvicorn server from your terminal (see next question).

***

### **5. What is the default server used by FastAPI?**

FastAPI itself is a framework, not a server. It requires an **ASGI (Asynchronous Server Gateway Interface)** server to run.

The recommended and most commonly used server for FastAPI is **Uvicorn**. Uvicorn is a lightning-fast ASGI server built on `uvloop` and `httptools`. While you can use other ASGI servers like Hypercorn or Daphne, the official documentation and community heavily favor Uvicorn.

***

### **6. How do you run a FastAPI application using uvicorn?**

To run a FastAPI application with Uvicorn, you use the `uvicorn` command in your terminal.

Assuming your FastAPI application is in a file named `main.py` and the FastAPI instance is named `app` (i.e., `app = FastAPI()`), you would run the following command:

```bash
uvicorn main:app --reload
```

Let's break down this command:
*   **`uvicorn`**: The command to start the Uvicorn server.
*   **`main:app`**: This tells Uvicorn where to find the ASGI application.
    *   `main`: The Python module (`main.py`).
    *   `app`: The FastAPI instance object inside `main.py`.
*   **`--reload`**: This is an optional but very useful flag for development. It tells Uvicorn to automatically restart the server whenever you save changes to your code. This flag should **not** be used in production.

***

### **7. What is an ASGI application, and how does FastAPI relate to ASGI?**

**ASGI (Asynchronous Server Gateway Interface)** is a standard interface between asynchronous Python web servers, frameworks, and applications. It is the modern successor to WSGI (Web Server Gateway Interface), designed specifically to handle asynchronous operations.

*   **Key Idea**: ASGI allows for multiple, concurrent events per application. This makes it ideal for handling long-lived connections like WebSockets and other real-time applications, in addition to standard HTTP request-response cycles.

**How FastAPI relates to ASGI:**

FastAPI is an **ASGI framework**. This means it is designed to communicate with an ASGI server (like Uvicorn). The server handles the low-level network I/O and passes the connection details to FastAPI in a standardized format. FastAPI then processes the request, handles routing, validation, etc., and sends a response back to the server to be delivered to the client. This separation of concerns allows FastAPI to focus on high-level features while the ASGI server handles the performance-critical network management.

***

### **8. How does FastAPI automatically generate documentation?**

FastAPI's automatic documentation is a core feature that works by leveraging open standards and the structure of your code:

1.  **OpenAPI Standard**: FastAPI uses the **OpenAPI** specification (formerly Swagger) to describe your API. It introspects your code—including path operations, parameters, request bodies, and responses—and generates a JSON schema that conforms to this standard. This schema is available by default at the `/openapi.json` endpoint.

2.  **Pydantic Models**: When you use Pydantic models to define request bodies or responses, FastAPI uses them to generate the **JSON Schema** definitions that are included in the OpenAPI document. This includes details like data types, validation rules (e.g., required fields), and examples.

3.  **Code Introspection**: Information from your path operation decorators (`@app.get`, `@app.post`), function parameters (path, query, body), type hints, and docstrings are all used to enrich the OpenAPI schema with metadata like descriptions, tags, and status codes.

This generated OpenAPI schema is then used to power the two built-in interactive documentation UIs.

***

### **9. What are the two built-in documentation UIs provided by FastAPI?**

FastAPI provides two interactive API documentation interfaces out of the box, both of which are automatically generated from your OpenAPI schema.

1.  **Swagger UI**: Available by default at the `/docs` URL.
2.  **ReDoc**: Available by default at the `/redoc` URL.

You can access them by running your application and navigating to `http://127.0.0.1:8000/docs` or `http://127.0.0.1:8000/redoc`.

***

### **10. What is the difference between /docs and /redoc in FastAPI?**

While both `/docs` and `/redoc` serve as documentation for your API, they offer different user experiences and are suited for different use cases.

| Feature | `/docs` (Swagger UI) | `/redoc` (ReDoc) |
| :--- | :--- | :--- |
| **Primary Purpose** | **Interactive API exploration and testing**. It's designed for developers to try out the API endpoints directly from the browser. | **Clean, readable, and structured documentation presentation**. It focuses on providing a clear and comprehensive view of the API specification. |
| **Interactivity** | **Fully interactive**. You can make live API calls to your endpoints, provide parameters, view the responses, and see the corresponding `curl` commands. | **Read-only**. It does not have a "Try it out" feature to make live API calls. Its purpose is purely for documentation display. |
| **Layout** | A functional and interactive layout that lists all endpoints. Each endpoint can be expanded to view details and execute requests. | A clean, single-page, three-panel layout that presents the documentation in a more organized, book-like, and hierarchical manner. |
| **Use Case** | Ideal for **development and testing**, allowing developers to quickly interact with and debug the API without needing a separate client like Postman. | Ideal for **sharing with consumers** of the API (e.g., front-end developers, third-party integrators) who need a clear and easy-to-read reference. |