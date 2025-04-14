# Backend Framework: FastAPI
- Version: 0.105.0
- Key dependencies:
  - uvicorn (ASGI server)
  - pydantic (data validation)
  - sqlalchemy (ORM)

# Database: PostgreSQL - Supabase
 - Using SQLAlchemy as ORM (2.0.23)
 - Using psycopg2-binary (2.9.9) as PostgreSQL adapter

This is an excellent technology stack with several advantages:

1. FastAPI is a modern, high-performance framework with:

  - Built-in OpenAPI documentation
  - Async support
  - Type checking with Pydantic
  - Fast performance (on par with Node.js)

2. PostgreSQL + SQLAlchemy provides:
  - Robust relational database capabilities
  - Excellent query performance
  - Strong data integrity
  - Scalability for F1 statistics data


For hosting, this stack is compatible with:

 - Cloud platforms (AWS, Azure, GCP)
 - Container services (Docker + Kubernetes)
 - Traditional VPS providers