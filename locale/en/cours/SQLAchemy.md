---
schema_version: 1
uid: 01M02EX5C8FCGH90Q4BT48TJB1
titre: SQLAlchemy
aliases:
- SQLAlchemy
type: fiche
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- python
- bases-de-donnees
- orm
- sqlalchemy
resume: 'Getting started guide for SQLAlchemy: installation, creating an engine, model declaration, and CRUD operations.'
niveau: intermediaire
prerequis:
- '[[Bases de données relationnelles]]'
auteurs:
- Michaël Launay
langue: en
date_creation: 2023-01-27
date_modification: 2026-08-18
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5C813RHG8WWEQ0FC5CJ
empreinte_source: 5f1d7b44af133fb59ebe59bcfd98059d
---
SQLAlchemy is a Python library that allows working with relational databases transparently. It provides a simple and intuitive way to create, read, update, and delete data in a database, using a syntax close to that of SQL.

To start using SQLAlchemy, you must first install it using pip:

```bash
pip install sqlalchemy
```

Once installed, you can import the library into your Python script:

```python
from sqlalchemy import create_engine, Column, Integer, String
from sqlalchemy.ext.declarative import declarative_base
```
To connect to a database, you can use the `create_engine()` function from SQLAlchemy. For example, to connect to a MySQL database, you can use the following syntax:

```python
engine = create_engine('mysql://username:password@host:port/database')
```

Once connected, you can use the `declarative_base()` class to declare your data models. For example, here is how to declare a "users" table with "id" and "name" columns:

```python
Base = declarative_base()

class User(Base):
    __tablename__ = 'users'
    id = Column(Integer, primary_key=True)
    name = Column(String)

```

To create the "users" table in the database, you can use the `create_all()` method of the `Base` class:

```python
Base.metadata.create_all(engine)
```

You can then use objects of the `User` class to add, update, and delete data in the "users" table. For example, here is how to add a user:

```python
from sqlalchemy.orm import sessionmaker

Session = sessionmaker(bind=engine)
session = Session()

user = User(name='John Doe')
session.add(user)
session.commit()
```

You can also use queries to retrieve data from the "users" table, for example:

```python
from sqlalchemy import and_

users = session.query(User).filter(and_(User.name == 'John Doe')).all()
```

SQLAlchemy also offers advanced features such as transaction management, cascade updates, joins, and subqueries, among others. It is therefore a very powerful tool.

