# Web-Based Apartment Sales System

A role-based full-stack web application designed to manage apartment sales, property listings and related business operations.

## Academic Project

- University: Sri Lanka Institute of Information Technology (SLIIT)
- Module: SE2030 - Software Engineering
- Academic Year: Year 2, Semester 1
- Project Type: Group Project
- Individual Role: Admin Officer Module

## Project Overview

The system provides a centralized platform for managing apartment listings, customer purchase requests, sales orders, promotions, invoices, payments and customer support.

Different user roles have access to dedicated interfaces based on their responsibilities.

## My Individual Contribution

My primary responsibility in the original university group project was the Admin Officer module.

- Implemented apartment CRUD operations.
- Managed apartment details, pricing and availability.
- Integrated apartment management with the database.
- Supported the retrieval and display of apartment information.

## Portfolio Enhancements

After completing the academic project, I revisited the application to improve its presentation and practical usability.

- Redesigned the apartment management interface.
- Improved apartment creation and editing forms.
- Enhanced property image upload and preview functionality.
- Modernized customer-facing apartment listings.
- Improved interface consistency across selected modules.
- Configured the local SQL Server environment.
- Separated sensitive database credentials from tracked source code.
- Tested selected customer, sales and finance workflows.

## Technology Stack

| Technology | Purpose |
|---|---|
| Java | Backend development |
| Spring Boot 3.3.3 | Application framework |
| Spring MVC | Request handling |
| Spring Security | Authentication and authorization |
| Spring Data JPA | Database access |
| Hibernate | Object-relational mapping |
| Thymeleaf | Server-side HTML templates |
| HTML, CSS, JavaScript | Frontend development |
| Microsoft SQL Server | Relational database |
| Maven | Build and dependency management |
| Git and GitHub | Version control |

## System Architecture

```mermaid
flowchart TD
    A[User Interface - Thymeleaf] --> B[Spring MVC Controllers]
    B --> C[Service Layer]
    C --> D[Spring Data JPA Repositories]
    D --> E[(Microsoft SQL Server)]
    F[Spring Security] --> B
```

## System Modules

| Module | Functionality |
|---|---|
| Admin Officer | Apartment management and CRUD |
| Customer | Browse apartments and submit purchase requests |
| Sales Manager | Lead management and sales orders |
| Finance Assistant | Invoices, payments, expenses and reports |
| Marketing Executive | Promotions and marketing activities |
| Customer Support | Customer feedback and support tickets |
| IT Technician | User and system management |

## Project Structure

```text
src/
  main/
    java/Group3/demo/
      Config/
      Controller/
      DTO/
      Entity/
      Repository/
      Service/
      Util/
    resources/
      static/
        css/
        js/
      templates/
      application.properties
  test/
pom.xml
mvnw
mvnw.cmd
```

## Getting Started

### Prerequisites

- Java JDK 21 (tested locally)
- Microsoft SQL Server
- SQL Server Management Studio (optional)
- Git
- IntelliJ IDEA or another Java IDE

### Database Configuration

Create a SQL Server database named:

```sql
CREATE DATABASE apartment_sales_new;
```

Ensure SQL Server is accessible through TCP port 1433.

Configure the following environment variables with your own database credentials:

- DB_USERNAME
- DB_PASSWORD
- DEMO_PASSWORD
- RESET_PASSWORD (minimum 12 characters, required for the staff password reset function)

DEMO_PASSWORD is required when the application creates new demonstration accounts.

Alternatively, create an ignored application-local.properties file in src/main/resources for local database credentials.

### Run the Application

On Windows:

```powershell
.\mvnw.cmd spring-boot:run
```

On Linux or macOS:

```bash
./mvnw spring-boot:run
```

Open the application:

http://localhost:8080/home

## Screenshots

### Admin Officer Module - My Individual Contribution

#### Admin Dashboard
![Admin Dashboard](screenshots/04-admin-dashboard.png)

#### Apartment Management
![Apartment Management](screenshots/05-apartment-management.png)

#### Create Apartment
![Create Apartment](screenshots/06-create-apartment.png)

### Customer Interface

#### Homepage
![Homepage](screenshots/01-homepage.png)

#### Apartment Listings
![Apartment Listings](screenshots/02-apartment-listings.png)

![More Apartment Listings](screenshots/03-apartment-listings-more.png)

#### Login Interface
![Login](screenshots/07-login.png)

#### Authenticated Customer Interface
![Customer Interface](screenshots/08-logged-in-interface.png)

#### Promotions and Offers
![Offers](screenshots/09-offers.png)

#### About Us
![About Us](screenshots/10-about.png)

#### Customer Feedback
![Feedback](screenshots/11-feedback.png)

#### Feedback and Support
![Support](screenshots/12-feedback-and-support.png)


## Learning Outcomes

- Full-stack web application development
- Model-View-Controller architecture
- CRUD implementation
- Relational database integration
- Role-based access control
- Object-oriented programming
- Application debugging and maintenance
- Git-based version control
- User interface improvements

## Project Status

Academic project maintained for learning and portfolio demonstration.

The application has been run locally using Java 21, Spring Boot and Microsoft SQL Server. Selected workflows have been tested. Further testing and security improvements would be required before production deployment.

## Project Team - Group 03

This project was collaboratively developed as part of the SE2030 Software Engineering module at the Sri Lanka Institute of Information Technology (SLIIT), Year 2 Semester 1.

| Team Member | Assigned Role |
|---|---|
| Dharmasena B.G.D. N | IT Technician |
| Leelarathna E. M. J. A | Finance Assistant |
| Wijesinghe Y. A. H. D | Customer Support Officer |
| Dombagammana K. D. M. W. O | Marketing Executive |
| Pahalawaththage P. W. I. H | Sales Manager |
| **Malewana G.I.D.M** | **Admin Officer** |

## Acknowledgements

This application was originally developed through the collaborative efforts of all six members of Group 03.

Each team member contributed to the development of their assigned system module.

This repository presents the original academic group project with subsequent portfolio enhancements undertaken by Malewana G.I.D.M, whose primary academic responsibility was the Admin Officer module.

Special thanks to all team members for their collaboration, dedication and contributions throughout the project.