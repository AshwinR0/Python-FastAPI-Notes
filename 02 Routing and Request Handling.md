### **1. How do you define routes (endpoints) in FastAPI?**

In FastAPI, routes (also known as endpoints or path operations) are defined using **path operation decorators**. These decorators are methods of the FastAPI application instance (e.g., `app`).

The process is as follows:
1.  **Instantiate FastAPI**: Create an instance of the `FastAPI` class.
2.  **Use a Decorator**: Choose a decorator that corresponds to the desired HTTP method (e.g., `@app.get`, `@app.post`).
3.  **Specify the Path**: Provide the URL path for the endpoint as the first argument to the decorator (e.g., `"/users/"`).
4.  **Define the Path Operation Function**: Write a Python function directly below the decorator. This function will be executed whenever a request to that path with the specified method is received.

**Example:**

```python
from fastapi import FastAPI

app = FastAPI()

# A GET route at the path "/"
@app.get("/")
def read_root():
    return {"message": "Welcome to the homepage!"}

# A POST route at the path "/items/"
@app.post("/items/")
def create_item():
    return {"status": "Item created successfully"}
```

***

### **2. What are HTTP methods supported by FastAPI decorators?**

FastAPI provides decorators for all the standard HTTP methods, allowing you to create full RESTful APIs. The supported decorators are:

*   `@app.get()`: For `GET` requests, used to retrieve data.
*   `@app.post()`: For `POST` requests, used to create new resources.
*   `@app.put()`: For `PUT` requests, used to update an existing resource completely.
*   `@app.delete()`: For `DELETE` requests, used to delete a resource.
*   `@app.patch()`: For `PATCH` requests, used for partial updates to a resource.
*   `@app.head()`: For `HEAD` requests, similar to `GET` but without the response body.
*   `@app.options()`: For `OPTIONS` requests, used to describe the communication options for the target resource.
*   `@app.trace()`: For `TRACE` requests, used to perform a message loop-back test along the path to the target resource.

***

### **3. How can you define path parameters in FastAPI? Give an example.**

Path parameters are dynamic parts of a URL path. They are defined using the same syntax as Python f-strings within the path string of the decorator. The value of the path parameter is then passed as an argument to the path operation function.

**To define a path parameter:**
1.  Enclose the parameter name in curly braces `{}` in the decorator's path string (e.g., `"/users/{user_id}"`).
2.  Declare the same parameter name as an argument in your path operation function, including a type hint.

FastAPI uses the type hint (e.g., `int`, `str`) for data conversion and validation.

**Example:**

```python
from fastapi import FastAPI

app = FastAPI()

# The path parameter is "item_id"
@app.get("/items/{item_id}")
def read_item(item_id: int): # The argument name must match the path parameter
    """
    Retrieves an item by its ID.
    The value from the URL will be converted to an integer.
    """
    return {"item_id": item_id, "description": f"This is item number {item_id}"}
```

If you navigate to `http://127.0.0.1:8000/items/123`, the function will receive `item_id=123` (as an integer). If you go to `http://127.0.0.1:8000/items/abc`, FastAPI will automatically return a `422 Unprocessable Entity` error with a clear message because "abc" is not a valid integer.

***

### **4. What is the difference between path parameters and query parameters?**

Path and query parameters are both ways to pass data to an API via the URL, but they serve different purposes.

| Aspect | Path Parameters | Query Parameters |
| :--- | :--- | :--- |
| **Purpose** | Used to identify a specific resource. They are a required part of the path. | Used to filter, sort, or paginate a collection of resources. They are optional modifiers. |
| **Syntax in URL** | Part of the URL path itself, enclosed in curly braces in the decorator. Example: `/users/{user_id}`. | Appended to the URL after a question mark `?`, as key-value pairs separated by ampersands `&`. Example: `/users?role=admin&active=true`. |
| **Declaration in Code** | Declared inside the path string of the decorator (e.g., `@app.get("/{item_id}")`) and as a function parameter. | Not declared in the path string. They are simply declared as function parameters that are *not* part of the path. |
| **Requirement** | Typically required. If a path parameter is missing, the route won't match. | Typically optional. The endpoint can function without them, often returning a default, unfiltered list. |

**Example combining both:**

```python
from fastapi import FastAPI

app = FastAPI()

# user_id is a path parameter
# skip and limit are query parameters
@app.get("/users/{user_id}/items")
def read_user_items(user_id: int, skip: int = 0, limit: int = 10):
    # URL: /users/5/items?skip=0&limit=20
    return {"user_id": user_id, "items": f"Showing {limit} items starting from {skip}"}
```

***

### **5. How do you define optional query parameters?**

To define an optional query parameter, you provide a default value of `None` to the parameter in the path operation function. You should also use `typing.Optional` (or `| None` in Python 3.10+) to let the type checker and editor know that the value can be `None`.

**Example:**

```python
from typing import Optional
from fastapi import FastAPI

app = FastAPI()

@app.get("/items/")
def read_items(q: Optional[str] = None): # 'q' is an optional query parameter
    if q:
        return {"q": q, "items": ["Item 1 matching query", "Item 2 matching query"]}
    return {"items": ["Item 1", "Item 2", "Item 3"]}
```

*   If you go to `/items/`, `q` will be `None`.
*   If you go to `/items/?q=search_term`, `q` will be `"search_term"`.

***

### **6. How do you validate query/path parameters (e.g., minimum/maximum values)?**

FastAPI provides a powerful way to add validation using the `Query` and `Path` functions from the `fastapi` module. You use them as the default value of the parameter.

`Query` is used for query parameters, and `Path` is used for path parameters.

**Example with `Query` validation:**

```python
from typing import Optional
from fastapi import FastAPI, Query

app = FastAPI()

@app.get("/search/")
def search_items(
    q: Optional[str] = Query(
        None,  # Default value
        min_length=3,
        max_length=50,
        title="Search Query",
        description="The query string to search for items."
    ),
    page: int = Query(1, gt=0, le=1000) # Must be greater than 0 and less than or equal to 1000
):
    results = {"query": q, "page": page}
    return results
```

**Example with `Path` validation:**

```python
from fastapi import FastAPI, Path

app = FastAPI()

@app.get("/items/{item_id}")
def get_item_by_id(
    item_id: int = Path(..., ge=1, le=100, title="The ID of the item to get")
):
    # The '...' (ellipsis) indicates that the parameter is required.
    # 'ge=1' means greater than or equal to 1.
    return {"item_id": item_id}
```

If the validation fails, FastAPI automatically returns a `422 Unprocessable Entity` response with a detailed JSON body explaining the error.

***

### **7. How can you define default values for parameters?**

You can define default values for parameters by providing a standard Python default value in the function signature.

*   **For query parameters**, this is the most common way.
*   **For path parameters**, a default value doesn't make sense as they are part of the path structure. You must provide a value for the route to match.
*   **For body parameters**, providing a default makes them optional in the request body.

**Example:**

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/items/")
# 'skip' has a default of 0, 'limit' has a default of 100
def read_items(skip: int = 0, limit: int = 100):
    return {"skip": skip, "limit": limit}
```

*   Request to `/items/`: will use `skip=0` and `limit=100`.
*   Request to `/items/?skip=10`: will use `skip=10` and `limit=100`.
*   Request to `/items/?limit=50`: will use `skip=0` and `limit=50`.

***

### **8. How do you pass multiple parameters to a route handler?**

You can pass multiple parameters to a route handler (the path operation function) by simply declaring them as arguments to the function. FastAPI will automatically identify whether each parameter is a path parameter, a query parameter, or a request body based on its name and type hint.

**Rules for identification:**
1.  If the parameter name is also in the path, it's a **path parameter**.
2.  If the parameter has a singular type (like `int`, `str`, `float`), it's assumed to be a **query parameter**.
3.  If the parameter is type-hinted with a Pydantic model, it's assumed to be a **request body**.

**Example:**

```python
from typing import Optional
from fastapi import FastAPI
from pydantic import BaseModel

class Item(BaseModel):
    name: str
    price: float

app = FastAPI()

@app.put("/users/{user_id}/items/{item_id}")
def update_user_item(
    user_id: int,                # Path parameter
    item_id: str,                # Path parameter
    item: Item,                  # Request body
    q: Optional[str] = None      # Optional query parameter
):
    return {
        "user_id": user_id,
        "item_id": item_id,
        "item_name": item.name,
        "query": q
    }
```

***

### **9. How can you handle request bodies in POST requests?**

To handle a request body, you use **Pydantic models**.

1.  **Define a Pydantic Model**: Create a class that inherits from `pydantic.BaseModel` and define the structure of your expected JSON body using standard Python type hints.
2.  **Declare it as a Parameter**: Add a parameter to your path operation function and type-hint it with the Pydantic model you created.

FastAPI will automatically:
*   Read the request body as JSON.
*   Validate the data against your Pydantic model.
*   If validation fails, return a detailed `422` error.
*   If validation succeeds, convert the JSON into an instance of your model and pass it to your function.

**Example:**

```python
from fastapi import FastAPI
from pydantic import BaseModel

# 1. Define the Pydantic model for the request body
class Item(BaseModel):
    name: str
    description: Optional[str] = None
    price: float
    tax: Optional[float] = None

app = FastAPI()

@app.post("/items/")
# 2. Declare the model as a parameter
def create_item(item: Item):
    print(f"Received item: {item.name}, Price: {item.price}")
    # You can access the data using dot notation, e.g., item.name
    return {"item_name": item.name, "item_price_with_tax": item.price + (item.tax or 0)}
```

***

### **10. How do you return custom HTTP status codes in FastAPI responses?**

FastAPI provides several ways to return a custom HTTP status code. The most common methods are:

**1. Using the `status_code` argument in the decorator:**
This is the simplest method and is used when a path operation *always* returns the same status code on success. The default is `200 OK`. For `POST` requests, it's common to use `201 Created`.

```python
from fastapi import FastAPI, status

app = FastAPI()

@app.post("/items/", status_code=status.HTTP_201_CREATED)
def create_item(name: str):
    return {"name": name, "message": "Item created successfully"}
```

**2. Returning a `Response` object:**
For dynamic status codes that depend on the logic inside your function, you can return a `Response` object (or its subclasses like `JSONResponse`).

```python
from fastapi import FastAPI, Response, status

app = FastAPI()
items_db = {"item1": "Apple", "item2": "Banana"}

@app.get("/items/{item_id}")
def get_item(item_id: str, response: Response):
    if item_id not in items_db:
        response.status_code = status.HTTP_404_NOT_FOUND
        return {"detail": "Item not found"}
    return {"item": items_db[item_id]}
```

**3. Raising an `HTTPException`:**
This is the recommended way to handle errors. When you raise an `HTTPException`, FastAPI will immediately stop executing the function and send the corresponding HTTP error response.

```python
from fastapi import FastAPI, HTTPException, status

app = FastAPI()
items_db = {"item1": "Apple", "item2": "Banana"}

@app.get("/items/{item_id}")
def get_item(item_id: str):
    if item_id not in items_db:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail=f"Item with ID '{item_id}' not found"
        )
    return {"item": items_db[item_id]}
```