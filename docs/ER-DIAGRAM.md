
# Bank Loan Service - Database ER Diagram

## 1. Overview

The Bank Loan Service application uses two main database tables:

- CUSTOMERS
- LOAN_APPLICATIONS

One customer can submit multiple loan applications. Each loan application belongs to one customer.

## 2. Entity Relationship Diagram

```mermaid
erDiagram
    CUSTOMERS ||--o{ LOAN_APPLICATIONS : submits

    CUSTOMERS {
        BIGINT id PK
        VARCHAR name
        VARCHAR email UK
        VARCHAR mobile
        VARCHAR username UK
        VARCHAR password
        VARCHAR role
    }

    LOAN_APPLICATIONS {
        BIGINT id PK
        BIGINT customer_id FK
        VARCHAR loan_type
        DECIMAL amount
        INT tenure_months
        DECIMAL annual_interest_rate
        DECIMAL monthly_income
        DECIMAL emi
        DECIMAL total_payable
        VARCHAR purpose
        VARCHAR status
        DATETIME applied_at
        DATETIME reviewed_at
        VARCHAR remarks
        BIGINT version
    }
```

## 3. CUSTOMERS Table

| Column | Description |
|---|---|
| id | Primary Key |
| name | Customer full name |
| email | Unique email address |
| mobile | Customer mobile number |
| username | Unique username |
| password | Encrypted password |
| role | CUSTOMER or ADMIN |

## 4. LOAN_APPLICATIONS Table

| Column | Description |
|---|---|
| id | Primary Key |
| customer_id | Foreign Key |
| loan_type | Type of loan |
| amount | Loan amount |
| tenure_months | Loan tenure |
| annual_interest_rate | Interest rate |
| monthly_income | Monthly income |
| emi | Monthly EMI |
| total_payable | Total payable amount |
| purpose | Loan purpose |
| status | Loan application status |
| applied_at | Application date |
| reviewed_at | Review date |
| remarks | Admin remarks |
| version | Version for optimistic locking |

## 5. Relationship

- One customer can have many loan applications.
- One loan application belongs to one customer.
- `customer_id` is the foreign key.
- Relationship: One-to-Many (1:N).

## 6. Technologies Used

- Java 17
- Spring Boot
- Spring MVC
- Spring Data JPA
- Hibernate
- MySQL
- Maven
- JSP
- HTML, CSS and JavaScript
