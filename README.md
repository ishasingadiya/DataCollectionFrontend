🗂️ Client Data Management System

This is a full-stack Single Page Application (SPA) designed for the collection and management of client-specific data. The application features a robust Spring Boot REST API backend and a reactive Angular frontend, handling data persistence with MySQL via JPA.

✨ Key Features

Client Management (CRUD): Complete functionality to Create, Read, Update, and Delete client records.
Reactive Forms: Angular frontend uses Reactive Forms for secure and validated data entry, matching the required fields (Name, Company Details, Location, Photos, etc.).
RESTful API: Developed with Spring Boot, providing clean and efficient endpoints for all data operations.
Database Integration: Uses Spring Data JPA with MySQL for robust data storage.
Export Functionality: Includes a service layer component for future implementation of Client Data Export to Excel.

🛠️ Technology Stack

Layer
Technology
Version / Tool
Backend
Java, Spring Boot, Spring Web, Spring Data JPA
Java 17+, Maven/Gradle
Database
MySQL
Configured for jdbc:mysql://localhost:3306/datacollection
Frontend
Angular, TypeScript, Reactive Forms
Angular CLI 17+
Development
XAMPP
Used for local MySQL/Database setup.


🚀 Setup and Installation

Follow these steps to get the application running on your local machine.

1. Prerequisites

You must have the following software installed:
Java Development Kit (JDK) 17+
Apache Maven or Gradle
Node.js and npm
Angular CLI: npm install -g @angular/cli
MySQL Database (e.g., using XAMPP or a dedicated MySQL server)

2. Backend Setup (Spring Boot)

Database Configuration:
Ensure your MySQL server is running (e.g., start Apache and MySQL modules in XAMPP).
Create a database named datacollection.
Verify the settings in application.properties (or application.yml):
Properties
spring.datasource.url=jdbc:mysql://localhost:3306/datacollection
spring.datasource.username=root
spring.datasource.password=isha123
# ddl-auto=update will automatically create the 'client' table
spring.jpa.hibernate.ddl-auto=update


Run the Backend:
Bash
# Navigate to the Spring Boot project root folder
./mvnw spring-boot:run

The API should start on http://localhost:8080.

3. Frontend Setup (Angular)

Install Dependencies:
Bash
# Navigate to the Angular project folder (e.g., data-collection-ui)
npm install


Run the Frontend:
Bash
ng serve --open

The Angular application will typically open in your browser at http://localhost:4200.

🔄 API Endpoints

The Angular frontend interacts with the following endpoints:
Method
Path
Description
POST
/api/clients
Creates a new client record (Data Collection Form Submission).
GET
/api/clients
Retrieves a list of all clients.
GET
/api/clients/{id}
Retrieves a single client record by ID.
PUT
/api/clients/{id}
Updates an existing client record.
DELETE
/api/clients/{id}
Deletes a client record.


📦 Deployment (Single-Jar Strategy)

For production, the recommended deployment strategy is to package the built Angular assets inside the Spring Boot JAR.
Build Angular for Production:
Bash
ng build


Build Spring Boot (including Angular assets):
If using Maven, ensure the frontend-maven-plugin is configured to copy the dist contents to src/main/resources/static.
Bash
./mvnw clean install


Run the Single JAR:
Bash
java -jar target/your-app-name.jar

The entire application will be accessible via the Spring Boot port (http://localhost:8080).
