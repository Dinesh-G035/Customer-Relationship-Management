# Customer Relationship Management

A console-based Customer Relationship Management (CRM) application built with Java and Maven. The application uses JDBC to connect to MySQL and provides role-based workflows for administrators, managers, and regular users.

## Features

- User login and sign-up
- Role-based dashboards for `admin`, `manager`, and `user`
- Customer and user management
- Customer feedback entry
- Sales task assignment and status updates
- Customer interaction tracking
- Sales recording
- System configuration
- Reporting and analytics

## Technology Stack

- Java
- Maven
- JDBC
- MySQL
- JUnit 3

## Project Structure

```text
src/main/java/com/
|-- Main/          Application entry point
|-- db/            JDBC database connection
|-- model/         Customer and User models
`-- service/       CRM business logic and console menus
src/test/java/     JUnit test sources
pom.xml             Maven configuration
```

## Prerequisites

Install the following before running the application:

- Java JDK 8 or later
- Apache Maven 3.x
- MySQL Server
- A MySQL database named `mini_crm`

## Database Setup

The application currently connects to:

```text
Host: localhost
Port: 3306
Database: mini_crm
```

The source code expects the following tables:

- `users`
- `customers`
- `feedback`
- `sales_tasks`
- `interactions`
- `sales`

Create the `mini_crm` database and the required tables before starting the application. Your database schema must include the columns referenced by the Java source, including login fields and foreign keys for customers, users, and sales tasks.

Before running the application, update the database connection values in `src/main/java/com/db/DBConnection.java`:

```java
DriverManager.getConnection(
    "jdbc:mysql://localhost:3306/mini_crm",
    "your_username",
    "your_password"
);
```

Do not commit real database passwords. Use environment-specific configuration or a secrets manager when using this project beyond local development.

## Build the Project

Open a terminal in the project directory and run:

```powershell
mvn clean package
```

## Run the Application

The application can be launched from Eclipse or another Java IDE by running `com.Main.App` as a Java application.

From Maven, generate the runtime classpath and launch the application with:

```powershell
mvn dependency:build-classpath -Dmdep.outputFile=target/classpath.txt
$classpath = "target/classes;" + (Get-Content target/classpath.txt -Raw)
java -cp $classpath com.Main.App
```

The console menu starts with options to log in, sign up, or exit.

## Run Tests

Run the existing Maven test suite with:

```powershell
mvn test
```

## Usage Notes

- Users are assigned roles such as `admin`, `manager`, or `user`.
- Admins and managers receive dashboard options for customer and reporting operations.
- Regular users can submit feedback and view or update assigned sales tasks.
- Menu choices are entered numerically at the console prompt.
