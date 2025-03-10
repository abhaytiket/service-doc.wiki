## **Tech Stack**
- **Backend:** Spring Boot 3 (Java)
- **Database:** H2 (for development), PostgreSQL (for production)
- **Authentication:** Basic HTTP Authentication
- **Documentation:** GitHub Wiki
- **Diagramming:** Mermaid.js (UML, C4 diagrams)

## **API Endpoints**
### **User Endpoints**
- **[`POST /users`](./users.md#create-user)** — Create a new user
- **[`GET /users/{id}`](./users.md#get-user-by-id)** — Retrieve a user by ID
- **[`PUT /users/{id}`](./users.md#update-user)** — Update a user's details
- **[`DELETE /users/{id}`](./users.md#delete-user)** — Delete a user
- **[`GET /users`](./users.md#list-users)** — List all users

### **Department Endpoints**
- **[`POST /departments`](./departments.md#create-department)** — Create a new department
- **[`GET /departments/{id}`](./departments.md#get-department-by-id)** — Retrieve a department by ID
- **[`PUT /departments/{id}`](./departments.md#update-department)** — Update department details
- **[`DELETE /departments/{id}`](./departments.md#delete-department)** — Delete a department
- **[`GET /departments`](./departments.md#list-departments)** — List all departments

### **Authentication**
- The service uses **Basic Authentication**.
- Clients must provide `username:password` in the `Authorization` header as `Basic Base64(username:password)`.

## **Database Schema**
```mermaid
erDiagram
    USER {
        int id
        string name
        int department_id
        string gender
    }
    DEPARTMENT {
        int id
        string name
        string city
    }
    USER ||--|{ DEPARTMENT : "FK_department_id -> id"
```

## **UML and C4 Diagrams (Mermaid.js)**

## **Use Case Diagrams**
### **User Management Use Case**
```mermaid
graph TD
    A[Admin] -->|Create User| B(Create User)
    A -->|Retrieve User| C(Retrieve User)
    A -->|Update User| D(Update User)
    A -->|Delete User| E(Delete User)
```

### **Department Management Use Case**
```mermaid
graph TD
    A[Admin] -->|Create Department| B(Create Department)
    A -->|Retrieve Department| C(Retrieve Department)
    A -->|Update Department| D(Update Department)
    A -->|Delete Department| E(Delete Department)
```

### **Class Diagram**
```mermaid
classDiagram
    class User {
        +Long id
        +String name
        +Department department
        +String gender
    }

    class Department {
        +Long id
        +String name
        +String city
        +List~User~ users
    }

    User --> Department : belongs to
    Department --> User : has many
```

### **Sequence Diagrams**
### **Sequence Diagram for User endpoints**
```mermaid
sequenceDiagram
    participant Client
    participant UserController
    participant UserService
    participant UserRepository
    participant Database

    Client->>UserController: POST /users
    UserController->>UserService: createUser(data)
    UserService->>UserRepository: save(data)
    UserRepository->>Database: INSERT INTO USER table
    Database-->>UserRepository: Success Response
    UserRepository-->>UserService: Success Response
    UserService-->>UserController: Success Response
    UserController-->>Client: 201 Created

    Client->>UserController: GET /users/{id}
    UserController->>UserService: getUserById(id)
    UserService->>UserRepository: findById(id)
    UserRepository->>Database: SELECT FROM USER WHERE ID = {id}
    Database-->>UserRepository: User Data
    UserRepository-->>UserService: User Data
    UserService-->>UserController: User Data
    UserController-->>Client: 200 OK

    Client->>UserController: PUT /users/{id}
    UserController->>UserService: updateUser(id, data)
    UserService->>UserRepository: save(updatedData)
    UserRepository->>Database: UPDATE USER SET ... WHERE ID = {id}
    Database-->>UserRepository: Success Response
    UserRepository-->>UserService: Success Response
    UserService-->>UserController: Success Response
    UserController-->>Client: 200 OK

    Client->>UserController: DELETE /users/{id}
    UserController->>UserService: deleteUser(id)
    UserService->>UserRepository: deleteById(id)
    UserRepository->>Database: DELETE FROM USER WHERE ID = {id}
    Database-->>UserRepository: Success Response
    UserRepository-->>UserService: Success Response
    UserService-->>UserController: Success Response
    UserController-->>Client: 204 No Content
```

### **Sequence Diagram for Department endpoints**
```mermaid
sequenceDiagram
    participant Client
    participant DepartmentController
    participant DepartmentService
    participant DepartmentRepository
    participant Database

    Client->>DepartmentController: POST /departments
    DepartmentController->>DepartmentService: createDepartment(data)
    DepartmentService->>DepartmentRepository: save(data)
    DepartmentRepository->>Database: INSERT INTO DEPARTMENT table
    Database-->>DepartmentRepository: Success Response
    DepartmentRepository-->>DepartmentService: Success Response
    DepartmentService-->>DepartmentController: Success Response
    DepartmentController-->>Client: 201 Created

    Client->>DepartmentController: GET /departments/{id}
    DepartmentController->>DepartmentService: getDepartmentById(id)
    DepartmentService->>DepartmentRepository: findById(id)
    DepartmentRepository->>Database: SELECT FROM DEPARTMENT WHERE ID = {id}
    Database-->>DepartmentRepository: Department Data
    DepartmentRepository-->>DepartmentService: Department Data
    DepartmentService-->>DepartmentController: Department Data
    DepartmentController-->>Client: 200 OK

    Client->>DepartmentController: PUT /departments/{id}
    DepartmentController->>DepartmentService: updateDepartment(id, data)
    DepartmentService->>DepartmentRepository: save(updatedData)
    DepartmentRepository->>Database: UPDATE DEPARTMENT SET ... WHERE ID = {id}
    Database-->>DepartmentRepository: Success Response
    DepartmentRepository-->>DepartmentService: Success Response
    DepartmentService-->>DepartmentController: Success Response
    DepartmentController-->>Client: 200 OK

    Client->>DepartmentController: DELETE /departments/{id}
    DepartmentController->>DepartmentService: deleteDepartment(id)
    DepartmentService->>DepartmentRepository: deleteById(id)
    DepartmentRepository->>Database: DELETE FROM DEPARTMENT WHERE ID = {id}
    Database-->>DepartmentRepository: Success Response
    DepartmentRepository-->>DepartmentService: Success Response
    DepartmentService-->>DepartmentController: Success Response
    DepartmentController-->>Client: 204 No Content
```

## **Activity Diagrams**
### **User Creation Flow**
```mermaid
flowchart TD
    Start --> InputData[Input User Data]
    InputData --> ValidateData{Is Data Valid?}
    ValidateData -->|Yes| SaveToDatabase[Save to Database]
    SaveToDatabase --> End
    ValidateData -->|No| Error[Return Error Response] --> End
```

### **Department Creation Flow**
```mermaid
flowchart TD
    Start --> InputData[Input Department Data]
    InputData --> ValidateData{Is Data Valid?}
    ValidateData -->|Yes| SaveToDatabase[Save to Database]
    SaveToDatabase --> End
    ValidateData -->|No| Error[Return Error Response] --> End
```

## **Statechart Diagrams**
### **User State Transition**
```mermaid
stateDiagram-v2
    [*] --> New
    New --> Active : Create User
    Active --> Inactive : Deactivate User
    Inactive --> Active : Reactivate User
    Active --> Deleted : Delete User
```

### **Department State Transition**
```mermaid
stateDiagram-v2
    [*] --> New
    New --> Active : Create Department
    Active --> Inactive : Mark as Inactive
    Inactive --> Active : Reactivate Department
    Active --> Deleted : Delete Department
```

## **C4 Model**
### **Context Diagram**
```mermaid
C4Context
    Person(admin, "Admin", "Manages users and departments")
    System(springboot_service, "Spring Boot CRUD Service", "Manages user and department data")
    Rel(admin, springboot_service, "Uses")
```

### **Container Diagram**
```mermaid
C4Container
    System_Boundary(springboot_service, "Spring Boot CRUD Service") {
        Container(webapp, "Spring Boot Application", "Java & Spring Boot", "Handles CRUD logic")
        ContainerDb(database, "PostgreSQL", "Stores user and department data")
    }
    Person(admin, "Admin")
    Rel(admin, webapp, "Uses")
    Rel(webapp, database, "Reads/Writes")
```

### **Component Diagram**
```mermaid
C4Component
    Container(webapp, "Spring Boot Application") 
        Container_Boundary(springContainer, "Spring Container") {
            Component(departmentController, "DepartmentController", "Handles Department API endpoints")
            Component(departmentService, "DepartmentService", "Business logic for departments")
            Component(userController, "UserController", "Handles User API endpoints")
            Component(userService, "UserService", "Business logic for users")
            Component(departmentRepository, "DepartmentRepository", "Data access for departments")
            Component(userRepository, "UserRepository", "Data access for users")
        }
        
    Rel(webapp, departmentController, "Uses")
    Rel(webapp, userController, "Uses")
    Rel(userController, userService, "Calls")
    Rel(departmentController, departmentService, "Calls")
    Rel(userService, userRepository, "Uses")
    Rel(departmentService, departmentRepository, "Uses")
```