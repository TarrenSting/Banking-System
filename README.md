# CSE202 Banking System

Object Oriented Analysis and Design with Java: JavaFX screens (boundary classes), controllers,
a domain model with a Bank facade, and MySQL storage through DAO classes.

    src/main/java/bank/view        JavaFX screens (no business logic)
    src/main/java/bank/controller  controllers: check the role, call the model, show the result
    src/main/java/bank/model       Bank, Customer, Account, Savings/Investment/Cheque, ...
    src/main/java/bank/dao         DAO interfaces, JDBC (MySQL) classes, PersistentBank
    src/main/java/bank/exception   exceptions
    src/main/java/bank/security    PasswordHasher
    src/test/java/bank/model       JUnit 5 tests
    database/schema.sql            the MySQL tables

## Run in GitHub Codespaces

1. In the terminal: cd /workspaces/Banking-System then  `mvn javafx:run`
2. Open the **Ports** tab, click the globe next to port **6080** and log in with password `bank123`.
   The Banking System window appears in that browser desktop.
3. Tests: `mvn test`

## Demo logins

| Username | Password | Role |
|---|---|---|
| teller1 | teller123 | Teller: customers, accounts, transactions view, monthly interest |
| customer1 | customer123 | Kabo Molefe: own accounts, deposit, withdraw, history |
| customer2 | customer123 | Kalahari Traders (company) |

