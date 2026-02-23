Console-Based Banking System (Hibernate + Maven)

A Console-Based Banking Management System developed using Java, Hibernate ORM, and Maven.
This application simulates core banking operations such as account creation, deposits, withdrawals, transaction logging, and transaction management — all through a command-line interface.

Project Description
This project demonstrates how Hibernate ORM is used to manage database operations in a banking system.
The application runs in the console and allows users to:
Create bank accounts
Deposit and withdraw money
View account details
Maintain transaction history
Perform transaction commit & rollback
Handle concurrency scenarios

The system follows a Layered Architecture:
Controller → Service → DAO → Hibernate → Database

Technologies Used
Java (JDK 8+)
Hibernate ORM
Maven
MySQL / Oracle Database
JDBC
JPA Annotations
Eclipse IDE / IntelliJ IDEA

Project Structure
BankingSystem-Hibernate/
│
├── src/main/java/
│   ├── model/          # Entity classes (User, Account, Transaction)
│   ├── dao/            # Database operations
│   ├── service/        # Business logic
│   ├── controller/     # Console interaction (Main class)
│   └── util/           # Hibernate configuration utility
│
├── src/main/resources/
│   └── hibernate.cfg.xml
│
├── pom.xml
└── README.md

Database Entities
User
Account
Transaction
AuditLog
RiskAnalysis

Relationships:
One User → Multiple Accounts
One Account → Multiple Transactions
Each Transaction → Linked to Audit Log

Features
Account Management
Create new account
View account details
Freeze account

Transaction Management
Deposit money
Withdraw money
Check balance
View transaction history

Transaction Handling
Hibernate Transaction API
Commit & Rollback
Savepoint demonstration
Concurrency conflict simulation
Deadlock handling (conceptual implementation)
