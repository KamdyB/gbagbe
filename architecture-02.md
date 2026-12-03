 System Design Decisions

Project: Student Productivity and Planning Application
Author: Sulaimon Rokeeb
Course: BU-SEN 209
Assignment: Second Assignment - Architectural Layers and Steps
Status: Draft for Member Two's review


1. Shape-of-System Decision

1.1 Selected system structure

The proposed system will use a client-server architecture with a monolithic backend.

It will consist of three main parts:

1. A frontend client responsible for displaying the application interface.
2. A backend server responsible for processing requests and application logic.
3. A relational database responsible for storing and retrieving application information.

The frontend will communicate with the backend through a REST API. The backend will communicate with the database to retrieve and store records.

The backend will initially operate as one application, with its internal responsibilities separated into modules.

1.2 Reasons for this decision

Simplicity: A single backend application is easier for a small development team to develop and maintain than multiple independently deployed services.

Development time: The team can focus on implementing the product's features without managing the additional communication and deployment requirements of microservices.

Cost: The proposed structure reduces the need for multiple backend hosting environments.

Maintainability: Backend responsibilities can still be separated into modules, making the code easier to understand and update.

Future flexibility: The architecture can be reconsidered if the application's requirements or scale change.

1.3 Alternatives considered

Microservices architecture: This approach separates application functionality into independently running services. It was not selected because the current project does not demonstrate a need for that additional complexity.

Serverless architecture: This could reduce server-management responsibilities, but the team has selected a conventional backend application as its initial approach because it is more straightforward to organise and explain within the current project.

1.4 System diagram

```mermaid
flowchart TD
USER[Student]
CLIENT[React Frontend]
API[Node.js and Express Backend]
LOGIC[Authentication and Application Logic]
DB[(PostgreSQL Database)]

USER <--> CLIENT
CLIENT <-->|REST API over HTTPS| API
API --> LOGIC
LOGIC <-->|Database queries| DB

```



2. Database Decision

2.1 Selected database

The proposed database is PostgreSQL, a relational database management system.

It will store application records such as user accounts, tasks, projects and opportunities if opportunity tracking is retained in the agreed release.

2.2 Reasons for selecting PostgreSQL

The application contains records with clear relationships:

- One user can create multiple tasks.
- One user can create multiple projects.
- A project can contain multiple tasks.
- One user can save multiple opportunities.

PostgreSQL supports relational tables, primary keys, foreign keys, constraints and transactions. These features make it appropriate for the proposed data structure.

2.3 Proposed database tables

Users

Field| Type| Purpose
id| UUID| Unique user identifier
email| VARCHAR| User email
password_hash| TEXT| Secure password hash
created_at| TIMESTAMP| Account creation time

Tasks

Field| Type| Purpose
id| UUID| Unique task identifier
user_id| UUID| Task owner
project_id| UUID, nullable| Related project
title| VARCHAR| Task name
description| TEXT, nullable| Additional details
due_date| TIMESTAMP, nullable| Task deadline
priority| VARCHAR| Task priority
status| VARCHAR| Task status
created_at| TIMESTAMP| Creation time
updated_at| TIMESTAMP| Last update time

Projects

Field| Type| Purpose
id| UUID| Unique project identifier
user_id| UUID| Project owner
name| VARCHAR| Project or area name
created_at| TIMESTAMP| Creation time

Opportunities (conditional feature)

Field| Type| Purpose
id| UUID| Unique opportunity identifier
user_id| UUID| Record owner
title| VARCHAR| Opportunity name
source_url| TEXT| Original opportunity link
deadline| TIMESTAMP, nullable| Application deadline
status| VARCHAR| Application status
created_at| TIMESTAMP| Creation time

2.4 Database relationships

- A user can have many tasks.
- A user can have many projects.
- A project can contain many tasks.
- A user can have many opportunities.

The "user_id" fields connect private records to their owners. The "project_id" field connects a task to a project where applicable.

Foreign keys will help maintain referential integrity.

2.5 Data protection

- Passwords must be stored as secure hashes, not plain text.
- Private records must be associated with their authenticated owner.
- The backend must check record ownership before allowing access or modification.
- Database credentials must not be committed to the public repository.
- Submitted information must be validated before storage.

2.6 Alternatives considered

A document database could store flexible records, but the application's data has clear relationships between users, tasks and projects.

PostgreSQL is therefore the preferred option for the proposed relational structure.


3. Hosting Decision

3.1 Proposed hosting arrangement

Component| Proposed platform| Responsibility
Frontend| Vercel| Hosts the user interface
Backend| Render| Runs the Node.js and Express API
Database| Neon| Provides managed PostgreSQL storage
Source code| GitHub| Stores and manages the codebase

These are proposed providers and must be checked against current pricing, limits and availability before implementation.

3.2 How the hosting arrangement works

1. The user opens the application through the frontend URL.
2. The frontend is delivered by Vercel.
3. When the user performs an action, the frontend sends a request to the backend API.
4. The backend processes the request.
5. The backend connects to the PostgreSQL database when information needs to be retrieved or stored.
6. The backend returns the result to the frontend.
7. The frontend displays the updated information.

3.3 Reasons for the proposed platforms

Vercel: Proposed for frontend deployment because it supports frontend applications and Git-based deployment workflows.

Render: Proposed for backend deployment because it can host a Node.js web service without requiring the team to manage a physical server.

Neon: Proposed for PostgreSQL hosting because it provides managed relational database infrastructure.

3.4 Hosting limitations

Before deployment, the team should investigate:

- Free-tier usage restrictions.
- Backend service inactivity or sleep behaviour.
- Database storage and connection limits.
- Backup and recovery options.
- Environment-variable configuration.
- Costs if usage increases.


4. What to Buy and What to Build

The proposed approach is to build product-specific functionality while using existing services for infrastructure and supporting capabilities.

Component| Decision| Reason
User interface| Build| It must support the product's specific planning workflows.
Task management logic| Build| It is a central product feature.
Daily and upcoming views| Build| They represent the product's main planning experience.
Project organisation| Build| The team needs control over how tasks are grouped.
Opportunity tracking| Build if approved| Its workflow must match the agreed requirements.
Database infrastructure| Use managed service| Reduces database administration work.
Frontend hosting| Use existing provider| Avoids building deployment infrastructure.
Backend hosting| Use existing provider| Allows the team to focus on backend development.
Authentication libraries| Evaluate and use where appropriate| Established libraries can reduce the risk of implementing security mechanisms incorrectly.
Version control| Use GitHub| Supports collaboration and change history.

4.1 Build-versus-buy reasoning

The team should build functionality that defines the product's value, including task creation, planning views and task organisation.

Infrastructure capabilities such as hosting and managed database operation can be provided by established services.

This allows the team to focus its development time on the application rather than recreating infrastructure that already exists.

5. Conclusion

The proposed system uses a client-server structure with a monolithic backend. PostgreSQL is proposed for storing structured application data, while Vercel, Render and Neon are proposed for frontend hosting, backend hosting and managed database infrastructure respectively.

The build-versus-buy approach focuses development effort on product-specific functionality while relying on existing services for infrastructure.

6. References

- PostgreSQL: https://www.postgresql.org/docs/
- Vercel: https://vercel.com/docs
- Render: https://render.com/docs
- Neon: https://neon.com/docs
- React: https://react.dev/
- Express: https://expressjs.com/
