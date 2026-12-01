---
layout: post
title: "Database Modeling & SQLAlchemy"
description: An article on Database modeling and SQLAlchemy, including how to create models, perform CRUD operations, and connect models to Flask APIs.
type: tangibles
comments: true
permalink: /sqlalchemy
---

# Database Modeling & SQLAlchemy

## Introduction

**Database modeling** is the process of deciding what information an application stores, how it is organized, and how different pieces of information relate to each other.

A good database model keeps data organized, reduces duplication, and makes application data easier to manage as a project grows.

### Key Concepts & Vocabulary

| Term | Definition |
|---|---|
| Model | A Python class representing a database table. |
| Primary Key | A unique identifier for each record in a table. |
| Foreign Key | A column that references a record in another table. |
| Relationship | A connection between records in different tables. |
| ORM | Object-Relational Mapping; allows developers to interact with databases using programming objects. |
| CRUD | Create, Read, Update, and Delete; the four fundamental database operations. |

**Common Database Relationships**

- **One-to-Many:** One record can be associated with multiple records in another table. Example: One user can create multiple projects.
- **Many-to-Many:** Multiple records can be associated with multiple records in another table. Example: Multiple students can enroll in multiple classes. These relationships typically use an additional junction table.
- **JSON / Flexible Data:** JSON columns allow flexible, nested data to be stored within a database record when a rigid table structure is unnecessary.

---

## Part 2: SQLAlchemy & Flask Initialization

[SQLAlchemy](https://www.sqlalchemy.org/) is a Python library that provides an Object-Relational Mapping (ORM) system. It allows developers to interact with databases using Python classes and objects instead of writing SQL queries for every operation.

SQLAlchemy is already integrated into the OCS `flask` repo. Before creating models, it is helpful to understand how Flask and SQLAlchemy are connected.

### How Does Initialization Work?

Open the `__init__.py` file in the `flask` repo.

There are two important objects:

- **`app`**: The Flask application object. It handles incoming requests and responses.
- **`db`**: The SQLAlchemy object. It provides the interface used to define models and interact with the database.

The general initialization process looks like this:

```python
from flask import Flask
from flask_sqlalchemy import SQLAlchemy

# Create the Flask application
app = Flask(__name__)

# Configure the database location
app.config['SQLALCHEMY_DATABASE_URI'] = database_uri

# Connect SQLAlchemy to Flask
db = SQLAlchemy()
db.init_app(app)
```

The current OCS `flask` repo initializes SQLAlchemy directly with `SQLAlchemy(app)` instead. Both approaches connect the database to the Flask application.

The `flask` repo also uses Flask-Migrate to manage database schema changes.

The database URI determines which database the application connects to. The `flask` repo uses SQLite during local development and can use MySQL in production.

**When creating new models, import the existing `db` object from `__init__.py`. Do not create another SQLAlchemy instance.**

```python
from __init__ import db
```

---

## Part 3: Creating SQLAlchemy Models

A SQLAlchemy model represents a table in your database. Each model is defined as a Python class that inherits from `db.Model`.

For example:

```python
from __init__ import db

class Event(db.Model):
    __tablename__ = 'events'

    id = db.Column(db.Integer, primary_key=True)
    _title = db.Column(db.String(255), nullable=False)
    _location = db.Column(db.String(255))

    def __init__(self, title, location):
        self._title = title
        self._location = location
```

**Important components:**

- `db.Model`: Provides the class with SQLAlchemy ORM functionality.
- `__tablename__`: Defines the corresponding database table's name.
- `db.Column()`: Defines a column and its data type.
- `primary_key=True`: Makes a column the unique identifier for each record.
- `nullable=False`: Prevents a column from being empty.
- `__init__()`: Initializes a new instance of the model.

Common SQLAlchemy data types include:

| SQLAlchemy Type | Description |
|---|---|
| `db.Integer` | Whole numbers |
| `db.String(length)` | Text with a specified maximum length |
| `db.Boolean` | True or false |
| `db.Date` | Date values |
| `db.DateTime` | Date and time values |
| `db.JSON` | Flexible JSON data |

### Defining Relationships

Models can also reference other models.

For example, an event might need to keep track of the user who created it:

```python
_creator_id = db.Column(
    db.Integer,
    db.ForeignKey('users.id'),
    nullable=False
)

creator = db.relationship('User', backref='created_events')
```

Here, `db.ForeignKey()` establishes the database connection, while `db.relationship()` makes it easier to access related Python objects.

For many-to-many relationships, SQLAlchemy can use a junction table containing foreign keys to both related tables.

**Look at `model/user.py` in the OCS `flask` repo for existing examples of these patterns.** The `UserSection` model demonstrates a junction table, while the `User` model also demonstrates JSON columns.

### Additional Model Functionality

Models can contain more than just database columns. Common additions include:

- **Constructors (`__init__`)** to initialize objects.
- **Properties and setters (`@property`)** to control how attributes are accessed and modified.
- **Validation methods** to check information before saving it.
- **CRUD methods** to manage database records.

This keeps database-related functionality organized within the model itself.

---

## Part 4: CRUD Operations

CRUD stands for **Create, Read, Update, and Delete**. These are the four basic operations used to manage database records.

The OCS `flask` repo implements these operations through methods inside its models.

### Create

Adds a new record to the database.

```python
def create(self):
    try:
        db.session.add(self)
        db.session.commit()
        return self
    except IntegrityError:
        db.session.rollback()
        return None
```

- `db.session.add()` stages the new object.
- `db.session.commit()` saves the changes.
- `db.session.rollback()` undoes the failed transaction if an integrity error occurs.

### Read

Retrieves information from a model object.

In the OCS `flask` repo, `read()` methods commonly return dictionaries so the information can be serialized into JSON for API responses.

```python
def read(self):
    return {
        "id": self.id,
        "title": self._title,
        "location": self._location
    }
```

### Update

Modifies an existing record.

```python
def update(self, title):
    self._title = title
    db.session.commit()
    return self
```

### Delete

Removes a record from the database.

```python
def delete(self):
    db.session.delete(self)
    db.session.commit()
```

### Querying Records

SQLAlchemy also makes it easy to retrieve records from a table.

```python
# Retrieve all events
events = Event.query.all()

# Retrieve one event by its ID
event = Event.query.filter_by(id=1).first()
```

To convert multiple model objects into JSON-ready dictionaries:

```python
json_ready = [event.read() for event in events]
```

---

## Part 5: Connecting Models to Flask APIs

Creating models allows Python to interact with the database, but the frontend cannot access the database directly.

Instead, Flask APIs act as the middle layer between the frontend and the database.

The general data flow is:

```text
Frontend (JavaScript)
        |
        | HTTP Requests / JSON
        v
Flask API (api/*.py)
        |
        v
SQLAlchemy Models (model/*.py)
        |
        v
Database
```

Each layer has a specific responsibility:

| Layer | Responsibility |
|---|---|
| Frontend | Sends requests and displays information. |
| Flask API | Handles requests, authentication, permissions, and responses. |
| SQLAlchemy Model | Defines database structures and performs database operations. |
| Database | Stores application information. |

For example, a `GET` request to an events API might retrieve records using:

```python
items = Event.query.all()

return [item.read() for item in items], 200
```

A `POST` request would receive information from the frontend, create a new model instance, and save it to the database.

In the OCS `flask` repo, these endpoints are commonly organized using Flask-RESTful resources in the `api/` directory.

---

## Part 6: General Database Development Workflow

When adding database functionality to a client project, the general workflow is:

1. **Identify the data:** Determine what information the feature needs to store and retrieve.
2. **Plan the structure:** Identify the necessary tables, columns, data types, keys, and relationships.
3. **Create the models:** Add Python model classes inside the `model/` directory, using existing examples in the OCS `flask` repo as references.
4. **Implement functionality:** Add constructors, validation, relationships, and CRUD methods as needed.
5. **Initialize the database:** Register new models with the database initialization workflow and create any necessary test data.
6. **Connect the API:** Add Flask endpoints that allow the frontend to interact with the models.
7. **Test:** Verify that records can be created, retrieved, updated, and deleted correctly.

**Important Database Note:** `db.create_all()` can create missing tables, but it does not automatically modify columns in existing tables. Schema changes should use the `flask` repo's supported migration or database update workflow. Review initialization scripts before running them, as some may rebuild tables and affect existing data.

---

## Connection to AP Computer Science Principles

Database modeling and SQLAlchemy connect to several concepts in the AP CSP curriculum.

**Big Idea 2: Data**

Applications organize and process digitally represented information to produce new information. Database modeling demonstrates how data can be structured, stored, retrieved, and used to solve problems.

**Big Idea 3: Algorithms and Programming**

SQLAlchemy demonstrates abstraction by allowing programmers to interact with database records through Python objects instead of managing every underlying SQL operation manually. Querying and processing records also provide opportunities to practice algorithms and data abstraction.

These concepts are relevant to AP CSP, but simply implementing a database does not automatically satisfy the Create Performance Task requirements. Students must still demonstrate the required programming concepts, including an appropriate list-based data abstraction and a student-developed algorithm.

For additional reference, see the [College Board AP Computer Science Principles Course Overview](https://apcentral.collegeboard.org/courses/ap-computer-science-principles).