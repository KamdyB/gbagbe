# 01 - System Architecture

**Project:** Student Productivity and Planning Application  
**Author:** Wosu-Ezi Kamdirichukwu Blossom  
**Course:** BU-SEN 209  
**Assignment:** Second Assignment - Architectural Layers and Steps  
**Status:** Team-reviewed draft

---

## 1. Architectural Layer and Step

### 1.1 Selected architectural approach

The application will use a **three-layer architecture** with a **monolithic backend**. The three layers are:

1. **Presentation layer:** the interface through which students interact with the application.
2. **Application layer:** the backend that receives requests, applies application rules and coordinates operations.
3. **Data layer:** the database responsible for storing and retrieving application records.

The backend will initially be deployed as one application. Its internal responsibilities will be separated into modules so that routes, controllers, business logic and database operations remain organised.

This approach is suitable for the current project because the application has a defined set of related features and is being developed by a small team. It avoids the additional deployment and communication overhead of microservices while keeping the codebase structured.

### 1.2 Presentation layer

The presentation layer is the part of the system users see and interact with.

Its responsibilities include:

- Displaying tasks and their deadlines.
- Providing forms for creating and editing tasks.
- Showing daily and upcoming task views.
- Allowing users to organise tasks by project or responsibility area.
- Displaying task status and feedback after user actions.
- Sending requests to the backend through the API.

**Selected technology: React.**

React will be used to build the user interface from reusable components. Examples include navigation, task cards, forms and dashboard sections. Reusable components will help keep the interface consistent and make it easier to update.

### 1.3 Application layer

The application layer receives requests from the frontend and applies the rules required to process them.

Its responsibilities include:

- Handling registration and login requests.
- Authenticating users and checking access permissions.
- Validating submitted task information.
- Creating, retrieving, updating and deleting records where supported.
- Applying task-status and ownership rules.
- Retrieving tasks for daily and upcoming views.
- Managing opportunity records if that feature is included in the agreed release.

**Selected technologies: Node.js and Express.js.**

Node.js provides the server-side JavaScript runtime, while Express.js provides routing and middleware for handling HTTP requests. The backend will be organised into routes, controllers, services, validation and data-access modules.

### 1.4 Data layer

The data layer stores and retrieves the application's persistent information.

The proposed records include:

- User accounts.
- Tasks.
- Projects or responsibility areas.
- Opportunities, if included in the agreed release.

**Selected technology: PostgreSQL.**

PostgreSQL is a relational database. It is suitable for the proposed data because records have clear relationships: a user can own multiple tasks, and a project can contain multiple tasks.

### 1.5 Architecture diagram

The diagram shows the main layers and the direction of communication between them.

```mermaid
flowchart TD
    U[Student]
    subgraph PL["Presentation Layer"]
        UI[React User Interface]
        FORMS[Forms and Interface Feedback]
    end
    subgraph AL["Application Layer"]
        API[Express REST API]
        AUTH[Authentication and Authorisation]
        VALID[Request Validation]
        CTRL[Controllers]
        SVC[Business Logic Services]
        DAL[Data Access Module]
    end
    subgraph DL["Data Layer"]
        DB[(PostgreSQL Database)]
    end

    U --> UI
    UI --> FORMS
    FORMS --> API
    API --> AUTH
    API --> VALID
    AUTH --> CTRL
    VALID --> CTRL
    CTRL --> SVC
    SVC --> DAL
    DAL <--> DB
    DAL --> SVC
    SVC --> CTRL
    CTRL --> API
    API --> UI
```

### 1.6 Example request flow: creating a task

When a student creates a task, the request passes through the layers as follows:

1. The student enters the task details in the React interface.
2. The frontend sends the task information to the backend through an HTTP request.
3. Express receives the request and directs it to the appropriate route.
4. Authentication and validation middleware check the request and submitted information.
5. The controller passes the valid request to the task service.
6. The service applies the task-creation rules and calls the data-access module.
7. The data-access module stores the task in PostgreSQL, linked to the authenticated user.
8. The backend returns a success or error response.
9. The frontend displays the result and updates the task list.

This flow keeps interface behaviour separate from application rules and database operations.

---

## 2. Backend Components

The backend will be organised into components with distinct responsibilities.

| Component | Responsibility | Why it is needed |
|---|---|---|
| Routes | Define API endpoints and connect requests to controllers. | Keeps the API structure organised. |
| Controllers | Receive HTTP requests, call the appropriate service and return responses. | Separates request handling from business rules. |
| Services | Apply application rules and coordinate operations. | Keeps business logic in one place rather than inside route handlers. |
| Authentication | Verify the identity of a user. | Protects account-based features. |
| Authorisation | Check whether the authenticated user can access a record. | Prevents users from accessing another user's private data. |
| Validation | Check submitted fields and formats. | Prevents invalid or incomplete data from entering the application. |
| Data access | Read and write records in PostgreSQL. | Separates database queries from business logic. |
| Error handling | Convert failures into consistent API responses. | Makes failures easier to understand and handle. |

### 2.1 Proposed backend modules

**Authentication module**

Handles registration, login and authentication checks. Passwords must be stored as secure password hashes, not plain text.

**User module**

Manages user account information and the ownership relationship between users and their records.

**Task module**

Handles task creation, retrieval, editing, deletion and status updates.

**Project module**

Handles the creation and retrieval of projects or responsibility areas and their relationship with tasks.

**Opportunity module**

If opportunity tracking is retained in the agreed release, this module will handle saved opportunity details, source links, deadlines and application status.

### 2.2 Proposed API endpoints

The following REST endpoints provide an initial interface between the frontend and backend.

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/auth/register` | Register a user. |
| POST | `/api/auth/login` | Authenticate a user. |
| GET | `/api/tasks` | Retrieve the authenticated user's tasks. |
| POST | `/api/tasks` | Create a task. |
| GET | `/api/tasks/:id` | Retrieve one task owned by the user. |
| PATCH | `/api/tasks/:id` | Update a task owned by the user. |
| DELETE | `/api/tasks/:id` | Delete a task owned by the user. |
| GET | `/api/projects` | Retrieve the user's projects or areas. |
| POST | `/api/projects` | Create a project or area. |

Opportunity endpoints will be added if the team retains opportunity tracking in the release scope. Every private endpoint must verify record ownership before returning, changing or deleting data.

---

## 3. Technology Choices

| Technology | Role | Reason for selection |
|---|---|---|
| React | Frontend library | Supports reusable interface components and a structured user interface. |
| JavaScript | Application programming language | Can be used across the frontend and Node.js backend, reducing the number of languages the team needs to work with. |
| Node.js | Backend runtime | Allows JavaScript to run on the server. |
| Express.js | Backend framework | Provides routing and middleware for building the REST API. |
| PostgreSQL | Relational database | Supports structured records, relationships, constraints and transactions. |
| REST API over HTTPS | Communication approach | Provides a clear request-and-response interface between frontend and backend. |
| Git and GitHub | Version control and collaboration | Supports branches, change history and team collaboration. |

### 3.1 Alternatives considered

**Backend framework:** Express.js is selected for the initial implementation because it provides a relatively small and direct way to define routes and middleware. A larger framework could introduce structure and features that may not be necessary for the current project size.

**Database:** PostgreSQL is selected because users, tasks and projects have clear relationships. A document-oriented database could also store the information, but a relational model makes these relationships and ownership constraints explicit.

**Architecture:** A microservices approach was considered but is not selected for the initial release. Splitting a small application into independently deployed services would add operational complexity without a demonstrated need.

### 3.2 Constraints and considerations

The implementation must account for:

- The team's experience with the selected technologies.
- Available development time.
- Hosting and database costs.
- Protection of users' private records.
- Reliable validation and error handling.
- Responsive use on mobile and desktop screens.

Offline viewing, offline editing and synchronisation are separate capabilities. They will require additional design and testing before being treated as implemented features.

---

## 4. Conclusion

The application will use a three-layer architecture with a monolithic backend. React will provide the presentation layer, Node.js and Express.js will handle API requests and application logic, and PostgreSQL will store persistent records.

Separating these responsibilities will make the system easier for the team to understand, test and maintain. The proposed structure also provides a practical foundation for the application's current requirements without introducing the additional complexity of microservices.

---

## 5. References

- React documentation: https://react.dev/
- Node.js documentation: https://nodejs.org/docs/
- Express documentation: https://expressjs.com/
- PostgreSQL documentation: https://www.postgresql.org/docs/
- Git documentation: https://git-scm.com/doc/

**Document note:** This file describes the team's proposed architecture for the assignment. Implementation details should remain consistent with the final decisions agreed by the team.
