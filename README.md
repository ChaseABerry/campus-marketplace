# Campus Market

### Full-Stack University Marketplace Application

**University of Tennessee at Chattanooga | CPSC 4910 Senior Capstone | Fall 2026**

**Role:** Backend/API Developer  
**Project Type:** Collaborative Full-Stack Software Development  
**Project Status:** Functional Beta

---

## Project Overview

Campus Market is a full-stack web application designed to provide university students with a centralized platform for buying and selling items within their campus community.

The application allows students to create accounts, browse university-specific marketplaces, search for products, create and manage listings, upload product photos, and complete simulated purchases.

The project combines software engineering, backend development, database management, application security, cloud infrastructure, and Agile development practices.

---

## My Role and Contributions

As the Backend/API Developer, my primary responsibilities focused on backend architecture, development environment configuration, database connectivity, and server-side application functionality.

My individual contributions included:

- Researching and selecting PHP as the backend technology.
- Configuring the backend development environment.
- Establishing connectivity between PHP and MySQL.
- Configuring OpenSSL and secure database communication.
- Supporting backend and API development.
- Troubleshooting database and server-side configuration issues.
- Collaborating with frontend, database, security, testing, and DevOps developers.
- Participating in Agile development and Jira task management.

Although backend development was my primary responsibility, I developed an understanding of the complete application architecture, including frontend integration, authentication, database design, security controls, testing, and deployment.

### Completed Jira Tasks

| Ticket | Responsibility |
|---|---|
| SCRUM-134 | Choose Backend Technology |
| SCRUM-138 | Create Environment Configuration |
| SCRUM-145 | Connect Backend to Database |

---

## Application Features

### User Authentication and Account Management

- Account registration
- Approved email-domain validation
- One-time beta email verification
- User login and logout
- Password hashing
- Authenticated user sessions
- Personal account dashboard

### Marketplace Functionality

- University-specific marketplace browsing
- Product search
- Category filtering
- Product listing creation
- Product photo uploads
- Listing editing and management
- Product availability tracking
- Simulated checkout
- Purchase history

### Administrator Functionality

- User account management
- Account verification management
- Password management
- Marketplace listing moderation
- Administrative activity logging

The checkout system is a classroom simulation and does not process real payments or collect banking information.

---

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| Backend | PHP 8.2+, PDO |
| Database | MySQL 8.0+ |
| Cloud Database | Aiven |
| Web Server | Apache |
| Containerization | Docker |
| Cloud Hosting | Render |
| Application Security | OpenSSL, SSL/TLS, CSRF Protection |
| Version Control | Git, GitLab, GitHub |
| Project Management | Jira, Agile, Scrum |
| Development Tools | PhpStorm, PowerShell |

---

## System Architecture

Campus Market uses a client-server architecture divided into presentation, application, and database layers.

```mermaid
flowchart TD
    A[User Web Browser] --> B[Frontend - HTML CSS JavaScript]
    B --> C[Apache Web Server]
    C --> D[PHP Application Layer]
    D --> E[Authentication and Registration]
    D --> F[Marketplace Services]
    D --> G[Administration Services]
    E --> H[PDO Database Access]
    F --> H
    G --> H
    H --> I[MySQL Database]
```

The application supports local development and a cloud deployment architecture using Docker, Render, and Aiven MySQL.

---

## Backend Architecture

The backend separates application responsibilities into dedicated PHP services.

| Component | Responsibility |
|---|---|
| Database | MySQL connectivity and PDO configuration |
| Environment Configuration | Application settings and environment variables |
| Registration Service | Account creation and registration validation |
| Authentication Service | User authentication |
| Verification Service | Beta account verification |
| Password Utility | Password hashing and verification |
| Session Manager | Session management and CSRF protection |
| Marketplace Service | Listings, searching and simulated purchases |
| Administration Service | Account management and listing moderation |

This modular structure separates database access, business logic, authentication, and marketplace functionality.

---

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | /api/health | Check application and database connectivity |
| POST | /api/register | Register a new account |
| POST | /api/login | Authenticate a user |
| GET | /api/session | Retrieve authenticated session information |
| POST | /api/logout | Terminate an authenticated session |

Additional server-side routes support marketplace functionality, account management, listing images, administration, and simulated checkout.

---

## Database Design

The application uses a relational MySQL database with ten tables.

| Table | Purpose |
|---|---|
| universities | University information and email domains |
| users | User accounts, password hashes and roles |
| email_verification_tokens | Temporary account verification records |
| categories | Marketplace product categories |
| listings | Product details, sellers, prices and availability |
| listing_images | Uploaded product photos |
| marketplace_purchases | Simulated purchase records |
| admin_password_changes | Administrative password change records |
| admin_actions | Administrative activity records |
| schema_migrations | Database migration tracking |

### Database Design Concepts

- Primary and foreign keys
- Relational data modeling
- Unique constraints
- Database indexes
- Data integrity
- Database transactions
- Schema migrations
- Persistent image storage

---

## Application Security

Security controls were incorporated into the application's design and implementation.

### Implemented Security Mechanisms

- Password hashing and verification
- Parameterized SQL queries using PDO
- Email-domain validation
- Expiring, single-use hashed verification tokens
- Session ID regeneration
- CSRF protection for applicable requests
- Role-based access control
- Server-side input validation
- University-based access restrictions
- Listing ownership verification
- Image upload validation
- Administrative activity logging
- Environment-based credential management
- TLS configuration for remote database connections

These controls demonstrate practical application security concepts and defensive software development. The project remains a beta application rather than a production-certified system.

---

## Cloud Infrastructure and Deployment

The project includes deployment configuration for:

- Docker containerization
- Apache web hosting
- Render cloud hosting
- Aiven managed MySQL
- Environment-based application configuration
- Database TLS certificate configuration
- Application health monitoring
- Database schema migrations

---

## Testing and Quality Assurance

The repository includes repeatable verification scripts covering:

- Database connectivity
- User registration
- Authentication
- Email verification
- Password management
- Marketplace functionality
- Administrative functionality

The team also documented acceptance tests involving invalid inputs, unauthorized access, cross-university restrictions, account management, and marketplace transactions.

---

## Agile Development and Collaboration

The application was developed by a five-person team using Agile and Scrum practices.

Team responsibilities included:

- Project management and full-stack development
- Backend and API development
- Frontend and user interface development
- Database design and application security
- Testing and DevOps

The team used GitLab merge requests, ticket-based development branches, and Jira sprint planning to organize the development process.

---

## Screenshots and Demonstration

Approved application screenshots and demonstration materials will be added to this repository.

---

## Key Skills Demonstrated

- Full-Stack Software Development
- Backend Engineering
- API Development
- Relational Database Management
- Application Security
- Authentication and Authorization
- Cloud Infrastructure
- Docker Containerization
- Software Testing
- Technical Troubleshooting
- Agile Project Management
- Collaborative Development

---

## Lessons Learned

This project strengthened my understanding of how frontend interfaces, backend services, databases, security controls, and cloud infrastructure work together within a complete software application.

It also provided practical experience in collaborative development, technical troubleshooting, secure configuration, database integration, and software architecture.

---

## Source Code Availability

The original application source code is maintained in a private collaborative repository.

This public repository serves as a professional project showcase documenting the application, its architecture, technical capabilities, and my individual contributions while respecting the ownership and privacy of the original team repository.

---

## Author

**Chase Berry**

Backend/API Developer | Cybersecurity | Software Development

University of Tennessee at Chattanooga

Bachelor of Science in Computer Science — Cybersecurity

[GitHub Profile](https://github.com/ChaseABerry)
