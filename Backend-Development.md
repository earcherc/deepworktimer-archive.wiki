#### Overview
This guide provides an overview of the technologies used in our backend, their structure, and the development cycle. The goal is to help you understand the architecture and workflow of our backend development.

#### Tech Stack

1. **GraphQL (Strawberry)**: Main API endpoint for front-end data querying.
2. **FastAPI**: High-performance framework for APIs, running inside a Docker container.
3. **Redis**: Caching and session management.
4. **Session-Based Authentication**: Securely manages user sessions.
5. **SQLModel (SQLAlchemy Abstraction)**: Simplifies interactions with the Postgres database.
6. **Postgres**: Primary database, running in a Docker instance.
7. **Amazon S3**: File storage service.
8. **Docker**: Provides isolated development environments ensuring consistency.

#### Backend Development Cycle

1. **Create Model (SQLModel)**
    - Define data models using `SQLModel`.
    - Example:
      ```python
      from sqlmodel import SQLModel, Field

      class User(SQLModel, table=True):
          id: int = Field(default=None, primary_key=True)
          name: str
          email: str
      ```

2. **Add to Schema (Strawberry)**
    - Create schema definitions using Strawberry.
    - Example:
      ```python
      import strawberry
      from models import User as UserModel

      @strawberry.type
      class User:
          id: int
          name: str
          email: str
      ```

3. **Define Input Types**
    - Define input types for mutations.
    - Example:
      ```python
      @strawberry.input
      class UserInput:
          name: Optional[str] = None
          email: Optional[str] = None
      ```

4. **Write Queries and Mutations**
    - Define queries and mutations in Strawberry.
    - Example Mutation:
      ```python
      @strawberry.type
      class Mutation:
          @strawberry.mutation
          def create_user(self, input: UserInput) -> User:
              user = UserModel(name=input.name, email=input.email)
              # Save user to the database
              return user
      ```
    - Example Query:
      ```python
      @strawberry.type
      class Query:
          @strawberry.field
          def get_user(self, id: int) -> User:
              # Fetch user from the database
              return user
      ```

5. **Run Migrations**
    - Use Alembic for database migrations.
    - Commands to run inside the backend Docker instance:
      ```sh
      alembic revision --autogenerate -m "Description of changes"
      alembic upgrade head
      ```
    - To downgrade:
      ```sh
      alembic downgrade -1
      ```
    - **Common Issues**:
        - **Multiple Heads**: This usually indicates an issue such as improper downgrades or references. Resolve by ensuring proper downgrade and reference management.
        - **Version Mismatch**: If you encounter a version mismatch error, ensure the database is in sync with the latest migration files:
          ```sh
          alembic current  # Check current version
          alembic heads    # Check latest versions
          ```
        - **Downgrading from Feature Branch**: Be cautious when downgrading from a feature branch migration before checking out master. Ensure your migrations are clean and synced before switching branches.

6. **Code Generation (GraphQL Codegen)**
    - Use GraphQL Codegen to generate frontend types based on your schemas.
    - Run codegen to generate types automatically.

7. **Test on Frontend**
    - Ensure frontend integrates seamlessly with the backend API.
    - Validate GraphQL API endpoints and mutations.

#### Access the API
- **Backend**: Access the API at [http://localhost/api](http://localhost/api)
- **GraphQL Testing Playground**: Use the GraphQL testing playground available at [http://localhost/api/graphql](http://localhost:8000/graphql)

#### Conclusion

This guide provides a succinct overview of our backend development architecture and workflow. For detailed implementation, please refer to the specific files and documentation within the repository. Happy coding!
