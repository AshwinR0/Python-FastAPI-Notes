
### **1. What are APIRouters in FastAPI?**

An **`APIRouter`** is a class in FastAPI that functions like a "mini" `FastAPI` application. Its primary purpose is to help you split your application's endpoints into smaller, more manageable, and reusable modules.

Think of it as a way to group and organize related routes. Instead of defining all your paths on the main `FastAPI` app instance, you can define them on one or more `APIRouter` instances, which are then connected to the main application.

This concept is similar to **Blueprints** in Flask or **Apps** in Django. Using `APIRouter` is the standard and recommended way to structure any FastAPI application that has more than a few endpoints.

**Key benefits:**
*   **Organization**: Keeps code for different resources (e.g., users, items, orders) in separate files, making the project easier to navigate.
*   **Maintainability**: Changes to one part of the API (e.g., user management) are isolated to a specific module.
*   **Reusability**: A router can potentially be shared across different projects.

***

### **2. How do you organize routes using `APIRouter`?**

Organizing routes with `APIRouter` is a straightforward process that greatly improves your project's structure.

**Step 1: Create a separate file for your router.**
It's common practice to create a `routers` directory and place router files inside it. For example, `routers/users.py`.

**Step 2: Create an `APIRouter` instance in the new file.**
In `routers/users.py`, import `APIRouter` and create an instance. You will define your path operations on this `router` object.

```python
# routers/users.py
from fastapi import APIRouter

router = APIRouter()

@router.get("/")
async def get_all_users():
    return [{"username": "user1"}, {"username": "user2"}]

@router.get("/{user_id}")
async def get_user(user_id: int):
    return {"user_id": user_id, "username": f"user{user_id}"}
```

**Step 3: Include the router in your main application file.**
In your `main.py` file, import the router object from your module and use `app.include_router()` to connect it to the main `FastAPI` application.

```python
# main.py
from fastapi import FastAPI
from .routers import users # Import the users module

app = FastAPI()

# Include the router from the users.py file
app.include_router(users.router)

@app.get("/")
async def root():
    return {"message": "Welcome to the main application"}
```
This structure keeps the main application file clean and serves as a central point for assembling the different parts of your API.

***

### **3. How can you mount routers to an app with prefixes (e.g., `/users`, `/items`)?**

To avoid repeating the same path prefix (like `/users`) in every decorator within a router file, you can specify a `prefix` when you include the router in the main app.

The `prefix` argument in `app.include_router()` will prepend a path to all the routes defined in that router.

**Example:**

Let's modify the previous example to use a prefix.

**`routers/users.py`** (No changes needed, paths are relative to the router)
```python
# routers/users.py
from fastapi import APIRouter

router = APIRouter()

@router.get("/")
async def get_all_users():
    return [{"username": "user1"}, {"username": "user2"}]

@router.get("/{user_id}")
async def get_user(user_id: int):
    return {"user_id": user_id, "username": f"user{user_id}"}
```

**`main.py`** (Add the `prefix` argument)
```python
# main.py
from fastapi import FastAPI
from .routers import users

app = FastAPI()

# All routes from users.router will now start with /users
app.include_router(users.router, prefix="/users")
```

Now the final paths will be:
*   `@router.get("/")` will become **`/users/`**.
*   `@router.get("/{user_id}")` will become **`/users/{user_id}`**.

This makes the code inside your router files cleaner and more portable.

***

### **4. How do you apply tags to routers for documentation grouping?**

Tags are used to group related path operations in the automatic API documentation (Swagger UI at `/docs` and ReDoc at `/redoc`). This makes your documentation much easier to navigate.

You can apply tags to all routes within a router using the `tags` argument. This can be done in two places, but applying it in the `APIRouter` constructor is the most common approach.

**Method 1: In the `APIRouter` constructor (Recommended)**
This is the cleanest method as it keeps all the router's configuration in one place.

**`routers/items.py`**
```python
from fastapi import APIRouter

# Define the tags when creating the router
router = APIRouter(
    prefix="/items",
    tags=["Items"] # This will group all routes in this file under "Items"
)

@router.get("/")
async def get_items():
    return ["Item 1", "Item 2"]
```

**`main.py`**
```python
from fastapi import FastAPI
from .routers import items

app = FastAPI()
app.include_router(items.router)
```
In the API docs, all endpoints from this router will now appear neatly organized under the "Items" heading.

**Method 2: In `app.include_router()`**
You can also apply tags when including the router, but this can be less organized if you have complex configurations.

```python
# main.py
# ...
app.include_router(items.router, prefix="/items", tags=["Items"])
```

***

### **5. How can you include dependencies at the router level?**

You can apply a list of dependencies to an entire `APIRouter`, which means that every path operation in that router will execute those dependencies. This is extremely useful for protecting an entire section of your API, for example, by requiring authentication for all user-related endpoints.

You add them using the `dependencies` argument in the `APIRouter` constructor.

**Important Note**: Router-level dependencies are executed for their side effects (e.g., checking a token and raising an `HTTPException` on failure). **Their return values are not passed to the endpoint functions.** If you need the value from a dependency (like the current user object), you must still explicitly declare it with `Depends()` in the endpoint's signature.

**Example:**
Let's create a dependency that checks for a special API key and protect all admin routes with it.

**`dependencies.py`**
```python
# dependencies.py
from fastapi import Header, HTTPException, status

async def verify_admin_key(x_admin_key: str = Header(...)):
    if x_admin_key != "super-secret-admin-key":
        raise HTTPException(status_code=status.HTTP_403_FORBIDDEN, detail="Admin key is missing or invalid")
    # This dependency doesn't need to return anything, it just validates.
```

**`routers/admin.py`**
```python
from fastapi import APIRouter, Depends
from ..dependencies import verify_admin_key

# Apply the dependency to the entire router
router = APIRouter(
    prefix="/admin",
    tags=["Admin"],
    dependencies=[Depends(verify_admin_key)]
)

@router.get("/dashboard")
async def get_admin_dashboard():
    # This endpoint is now protected. The verify_admin_key dependency
    # will run before this function is executed.
    return {"message": "Welcome to the admin dashboard!"}

@router.post("/reports")
async def create_report():
    return {"status": "Report created"}
```

Now, any request to `/admin/dashboard` or `/admin/reports` will fail with a `403 Forbidden` error unless the correct `X-Admin-Key` header is provided.