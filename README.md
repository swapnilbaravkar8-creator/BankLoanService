# 🏦 Bank Loan Management System

A Java Full Stack web application built using **Java, Spring Boot, Spring MVC, Hibernate, Spring Data JPA, MySQL and JSP**.

The application allows customers to register, log in, apply for loans, calculate monthly EMIs and track their loan application status. Administrators can review applications and approve or reject loan requests.

This project is developed for educational and portfolio purposes.

## 🚀 Features

### 👤 Customer Module
- Customer registration and login.
- Secure password hashing using BCrypt.
- Customer profile management.
- Apply for personal loans.
- Calculate estimated monthly EMI.
- View loan application details.
- Track loan application status.
- Cancel pending loan applications.

### 🔐 Admin Module
- Admin login.
- View loan applications.
- Review customer loan requests.
- Approve or reject loan applications.
- Add remarks to loan decisions.
- Manage application status.

### 💰 EMI Calculator
- Calculate monthly loan EMI.
- Display estimated repayment amount.
- Support different loan amounts and repayment tenures.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Java 17 | Programming language |
| Spring Boot 3.5.16 | Backend framework |
| Spring MVC | Web application architecture |
| Spring Data JPA | Database operations |
| Hibernate | ORM framework |
| MySQL 8 | Database |
| JSP & JSTL | Frontend rendering |
| HTML5 & CSS3 | UI development |
| JavaScript | Client-side functionality |
| Maven | Build management |
| JUnit 5 | Testing |
| Git & GitHub | Version control |

## 🏗️ Project Architecture

```text
Browser
   |
   v
JSP / HTML / CSS / JavaScript
   |
   v
Spring MVC Controllers
   |
   v
Service Layer
   |
   v
Repository Layer
   |
   v
Hibernate / Spring Data JPA
   |
   v
MySQL Database
```

## 📂 Project Structure

```text
BankLoanService/
│
├── src/main/java/com/tka/
│   ├── config/
│   ├── controller/
│   ├── dto/
│   ├── model/
│   ├── repo/
│   └── services/
│
├── src/main/resources/
│   ├── application.properties
│   └── static/
│       ├── css/
│       └── js/
│
├── src/main/webapp/
│   └── WEB-INF/jsp/
│
├── src/test/java/com/tka/
│
├── pom.xml
└── README.md
```

## ⚙️ Installation and Setup

### Prerequisites

- JDK 17 or later
- Maven 3.6.3 or later
- MySQL Server 8
- Eclipse / Spring Tool Suite / IntelliJ IDEA
- Web browser

### Step 1: Clone the Repository

```bash
git clone https://github.com/swapnilbaravkar8-creator/BankLoanService.git
```

### Step 2: Open the Project

Import the project into Eclipse or Spring Tool Suite as an existing Maven project.

### Step 3: Configure MySQL

Configure your local database credentials in `src/main/resources/application.properties`.

For public repositories, use environment variables instead of committing passwords.

Example configuration:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/bankloan?createDatabaseIfNotExist=true&serverTimezone=UTC
spring.datasource.username=${DB_USERNAME:root}
spring.datasource.password=${DB_PASSWORD}
```

Also replace the admin password configuration with an environment-based value before publishing:

```properties
bank.admin.username=${BANK_ADMIN_USERNAME:admin}
bank.admin.password=${BANK_ADMIN_PASSWORD}
```

Set the required environment variables before starting the application.

### Step 4: Build the Project

```bash
mvn clean package
```

### Step 5: Run the Application

```bash
java -jar target/BankLoanService.war
```

### Step 6: Open in Browser

```text
http://localhost:8080/
```

## 🧪 Testing

The project includes automated tests for:

- EMI calculation.
- Customer registration.
- Customer authentication.
- Loan application workflow.
- Admin approval and rejection.
- Loan status tracking.
- Access control.

Run tests using:

```bash
mvn test
```

## 🔒 Security Features

- BCrypt password hashing.
- Session-based authentication.
- Customer and admin access separation.
- CSRF request-token validation.
- Input validation.
- Protection against unauthorized loan access.

## 📸 Application Screenshots

Screenshots will be added here after capturing the customer portal, admin dashboard, loan application form and loan status pages.

## 🔮 Future Enhancements

- React.js frontend integration.
- REST API development.
- Spring Security integration.
- Email notifications.
- Loan repayment management.
- Advanced admin dashboard.
- Docker deployment.
- Cloud hosting.

## Database ER Diagram

The following diagram shows the database relationship between customers and loan applications.

[View Database ER Diagram](docs/ER-DIAGRAM.md)

## 👨‍💻 Developer

**Swapnil Baravkar**

Java Full Stack Developer | Fresher

📍 Pune, Maharashtra, India

- GitHub: https://github.com/swapnilbaravkar8-creator
- LinkedIn: https://www.linkedin.com/in/swapnil-baravkar-0b8361350

---

⭐ If you find this project useful, consider giving it a star!

*This is an educational loan-management application. It does not issue real loans or process financial transactions.*
