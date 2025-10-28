
### **1. How do you integrate a database (e.g., SQLAlchemy) with FastAPI?**

Integrating a database like PostgreSQL or MySQL using SQLAlchemy (the most common ORM in the Python world) involves a structured, multi-file setup.

**Prerequisites:** Install SQLAlchemy and a database driver. For PostgreSQL, a popular choice is `psycopg2` (or `asyncpg` for async).

```bash
pip install sqlalchemy "psycopg2-binary"
```

The integration process follows these key steps, typically organized into separate files for clarity:

**Step 1: Create a `database.py` file for connection setup.**
This file will contain all the boilerplate for connecting to your database.
*   **Database URL**: Define the connection string.
*   **SQLAlchemy Engine**: Create the engine, which is the core interface to the database.
*   **SessionLocal**: Create a session factory. This will be used to generate new `Session` objects for each request.
*   **Declarative Base**: Create a `Base` class that your ORM models will inherit from.

```python
# database.py
from sqlalchemy import create_engine
from sqlalchemy.ext.declarative import declarative_base
from sqlalchemy.orm import sessionmaker

SQLALCHEMY_DATABASE_URL = "postgresql://user:password@postgresserver/db"

engine = create_engine(SQLALCHEMY_DATABASE_URL)

SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)

Base = declarative_base()
```

**Step 2: Create a `models.py` file for your ORM models.**
Define your database tables as Python classes that inherit from the `Base` you created.

```python
# models.py
from sqlalchemy import Column, Integer, String, Boolean
from .database import Base

class User(Base):
    __tablename__ = "users"

    id = Column(Integer, primary_key=True, index=True)
    email = Column(String, unique=True, index=True)
    hashed_password = Column(String)
    is_active = Column(Boolean, default=True)
```

**Step 3: Create a `schemas.py` file for your Pydantic models.**
These models define the shape of the data for your API (request bodies and responses). They are separate from your ORM models.

```python
# schemas.py
from pydantic import BaseModel

class UserBase(BaseModel):
    email: str

class UserCreate(UserBase):
    password: str

class User(UserBase):
    id: int
    is_active: bool

    class Config:
        orm_mode = True # Crucial for converting ORM objects to Pydantic models
```

**Step 4: Create a `crud.py` file for database operations.**
This file (CRUD stands for Create, Read, Update, Delete) contains reusable functions to interact with the database. These functions will take a `db: Session` object as an argument.

```python
# crud.py
from sqlalchemy.orm import Session
from . import models, schemas

def get_user(db: Session, user_id: int):
    return db.query(models.User).filter(models.User.id == user_id).first()

def create_user(db: Session, user: schemas.UserCreate):
    # In a real app, hash the password here
    db_user = models.User(email=user.email, hashed_password=user.password)
    db.add(db_user)
    db.commit()
    db.refresh(db_user)
    return db_user
```

**Step 5: Use it all in your `main.py` with a dependency.**
Finally, in your main application file, create a dependency to manage the database session and use your CRUD functions in your path operations.

```python
# main.py
from fastapi import Depends, FastAPI, HTTPException
from sqlalchemy.orm import Session

from . import crud, models, schemas
from .database import SessionLocal, engine

models.Base.metadata.create_all(bind=engine) # Creates the tables

app = FastAPI()

# Dependency to get a DB session
def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()

@app.post("/users/", response_model=schemas.User)
def create_user(user: schemas.UserCreate, db: Session = Depends(get_db)):
    # ... check if user already exists ...
    return crud.create_user(db=db, user=user)
```

***

### **2. What’s the role of a database session dependency?**

The database session dependency (the `get_db` function in the example above) is a critical piece of the integration. Its primary role is to **manage the lifecycle of a database session for a single API request**.

Here's what it does:
1.  **Provides a Session**: When an endpoint that depends on `get_db` is called, the dependency creates a new, independent database session from the `SessionLocal` factory.
2.  **Ensures Isolation**: Each request gets its own session. This prevents issues where one request's uncommitted data could interfere with another's.
3.  **Manages Cleanup**: It uses a `try...finally` block with `yield` to ensure that the database session is **always closed** after the request is finished, whether the request was successful or an error occurred. This is crucial for returning the connection to the connection pool and preventing connection leaks, which can exhaust database resources.
4.  **Enables Dependency Injection**: By providing the session via FastAPI's DI system, it makes your CRUD functions and path operations easy to test. In tests, you can override this dependency to provide a session to a test database instead.

In short, the session dependency is a robust pattern that encapsulates the boilerplate of connection management, making your endpoint logic clean and focused on business rules.

***

### **3. How do you handle database connection lifecycle (open/close)?**

The connection lifecycle is handled by the **session dependency** using the `yield` pattern.

Let's break down the `get_db` function's lifecycle management:

```python
def get_db():
    # 1. A request comes in, and the dependency is called.
    #    A new session is created, which gets a connection from SQLAlchemy's engine pool.
    db = SessionLocal()
    try:
        # 2. The 'yield' statement provides the session object to the path operation.
        #    The code pauses here while the endpoint and any other dependencies run.
        yield db
    finally:
        # 3. After the response has been generated and the endpoint function is finished,
        #    the code resumes here.
        # 4. 'db.close()' is called. This does NOT close the actual TCP connection.
        #    Instead, it returns the connection to the SQLAlchemy connection pool,
        #    making it available for the next request.
        db.close()
```
This `try...finally` structure guarantees that `db.close()` is called even if an exception is raised within the path operation, preventing resource leaks.

***

### **4. How do you manage async vs sync DB operations in FastAPI?**

FastAPI is an async framework, but most standard database drivers (like `psycopg2` for PostgreSQL or `mysqlclient` for MySQL) are **synchronous**. Running a synchronous DB query in an async function will block the entire server's event loop, destroying the performance benefits of `async`.

You have two main strategies to handle this:

**Strategy 1: Use a Synchronous Library in `def` Endpoints (The Simple Way)**
If your application is primarily interacting with a database, you can define your path operation functions as regular `def` functions instead of `async def`.

```python
@app.post("/users/")
def create_user(user: schemas.UserCreate, db: Session = Depends(get_db)):
    # This is a regular 'def' function.
    # FastAPI is smart enough to run this in an external thread pool,
    # so it won't block the main event loop.
    return crud.create_user(db=db, user=user)
```
This is the simplest and often sufficient approach. FastAPI runs synchronous (`def`) endpoints in a separate thread pool, preventing them from blocking the async event loop.

**Strategy 2: Use an Asynchronous Database Library (The Performant Way)**
For maximum performance in I/O-heavy applications, you should use an async-native database library. For SQLAlchemy, this means using a driver like `asyncpg` for PostgreSQL or `aiomysql` for MySQL.

This requires a different setup:
*   Install the async driver: `pip install asyncpg`
*   Use SQLAlchemy's `AsyncSession` and `create_async_engine`.
*   Your database dependency and CRUD functions must all be `async def` and use `await` for every database call.

**Example of an async setup:**

**`database.py` (Async version):**
```python
from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession
from sqlalchemy.orm import sessionmaker

SQLALCHEMY_DATABASE_URL = "postgresql+asyncpg://user:password@postgresserver/db"
engine = create_async_engine(SQLALCHEMY_DATABASE_URL)
AsyncSessionLocal = sessionmaker(engine, class_=AsyncSession, expire_on_commit=False)
```

**`main.py` (Async version):**
```python
# Async dependency
async def get_db():
    async with AsyncSessionLocal() as session:
        yield session

@app.post("/users/")
async def create_user_async(user: schemas.UserCreate, db: AsyncSession = Depends(get_db)):
    # All DB calls must now be awaited
    db_user = models.User(email=user.email, hashed_password=user.password)
    db.add(db_user)
    await db.commit()
    await db.refresh(db_user)
    return db_user
```
This approach is more complex but offers the best performance for applications that need to handle many concurrent I/O operations (not just the database).

***

### **5. How do you use ORMs like SQLAlchemy with FastAPI models?**

You use them together but keep them **separate**. This is a key architectural principle.

*   **SQLAlchemy Models (`models.py`)**: These define the structure of your **database tables**. They are concerned with columns, data types, relationships, and constraints at the database level.

*   **Pydantic Models (`schemas.py`)**: These define the shape of your **API data**. They represent the JSON objects you expect in requests and send in responses. They are the public "contract" of your API.

The two are linked together during request processing and response generation:
1.  **Incoming Request (e.g., POST `/users`)**:
    *   The request body is parsed and validated into a Pydantic model (e.g., `UserCreate`).
    *   In your CRUD function, you take data from the `UserCreate` Pydantic object and use it to create an instance of the `User` SQLAlchemy model.
    *   You save the SQLAlchemy model instance to the database.

2.  **Outgoing Response (e.g., `GET /users/{id}`)**:
    *   You query the database and get back an instance of a SQLAlchemy model (e.g., a `User` object).
    *   You use this SQLAlchemy object to create/populate a Pydantic model instance (e.g., a `User` schema object). Pydantic's `orm_mode` is essential here (see next question).
    *   FastAPI then serializes the Pydantic model to JSON and sends the response.

This separation is beneficial because your API structure is not rigidly tied to your database schema. You can expose only certain database fields, rename them, or combine data from multiple tables into a single Pydantic response model.

***

### **6. How do you return database objects as Pydantic models safely?**

The key is to use `response_model` in your path operation decorator and enable **`orm_mode`** in your Pydantic model's `Config`.

1.  **Enable `orm_mode`**:
    In your Pydantic schema file, add an inner `Config` class to the model you intend to use for responses and set `orm_mode = True`.

    ```python
    # schemas.py
    from pydantic import BaseModel

    class User(BaseModel):
        id: int
        email: str

        class Config:
            orm_mode = True
    ```
    `orm_mode` tells Pydantic that it should try to read data not just from dictionaries (like `data['id']`) but also from object attributes (like `data.id`). This is how it reads data from a SQLAlchemy ORM object.

2.  **Use `response_model`**:
    In your endpoint, set `response_model` to your Pydantic schema. Then, you can directly return the SQLAlchemy object you fetched from the database.

    ```python
    # main.py
    @app.get("/users/{user_id}", response_model=schemas.User)
    def read_user(user_id: int, db: Session = Depends(get_db)):
        db_user = crud.get_user(db, user_id=user_id)
        if db_user is None:
            raise HTTPException(status_code=404, detail="User not found")
        
        # You can return the SQLAlchemy object directly!
        # Pydantic will read its attributes (db_user.id, db_user.email)
        # because of orm_mode=True.
        # It will also filter out any other fields, like 'hashed_password'.
        return db_user
    ```

This is **safe** because `response_model` acts as a filter. Even if your `models.User` SQLAlchemy object contains a `hashed_password` attribute, it will **not** be included in the final JSON response because it is not defined in the `schemas.User` Pydantic model. This prevents accidental leaking of sensitive data.

***

### **7. How do you handle transactions and rollback in FastAPI?**

Database transactions are managed at the session level. A transaction is a sequence of operations performed as a single logical unit of work. All operations must succeed, or none of them do.

**Committing a Transaction:**
When you call `db.commit()`, you are making all the changes made in the current session (adds, updates, deletes) permanent in the database.

```python
def create_item(db: Session, item_data):
    db_item = models.Item(**item_data)
    db.add(db_item)
    # The transaction is committed here.
    db.commit()
    return db_item
```

**Rolling Back a Transaction:**
A rollback undoes all the changes made in the session since the last commit. This is crucial for error handling. If an operation fails midway, you don't want to leave the database in a partially updated, inconsistent state.

You can implement this with a `try...except` block in your path operations or CRUD functions.

**Example with Rollback:**

Imagine you need to create a user and their initial profile in a single transaction. If creating the profile fails, you must also roll back the user creation.

```python
from fastapi import APIRouter, Depends, HTTPException
from sqlalchemy.orm import Session

# ... imports ...

@router.post("/signup_with_profile/")
def signup_with_profile(data: schemas.SignUpData, db: Session = Depends(get_db)):
    try:
        # Start of transaction (implicitly started with the session)
        
        # 1. Create the user
        db_user = models.User(email=data.email, password=data.password)
        db.add(db_user)
        
        # Simulate an error during profile creation
        if not data.profile_name:
            raise ValueError("Profile name cannot be empty")

        # 2. Create the profile
        db_profile = models.Profile(name=data.profile_name, user=db_user)
        db.add(db_profile)
        
        # 3. If everything succeeds, commit the entire transaction.
        db.commit()
        
    except Exception as e:
        # 4. If any error occurs, rollback everything.
        #    The user creation will be undone.
        db.rollback()
        raise HTTPException(status_code=400, detail=f"Failed to create user and profile: {e}")
        
    return {"message": "User and profile created successfully"}
```
This ensures that your database operations are **atomic**, a core principle of reliable database management.