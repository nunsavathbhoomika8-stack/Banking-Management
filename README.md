# Banking Management System (Python + MySQL)

## Description

This project is a **Banking Management System** developed using **Python and MySQL**.
It is a menu-driven console application that allows users to perform basic banking operations such as creating an account, depositing money, withdrawing money, generating a PIN, and viewing account details.

## Features

* Account Creation with validation
* Deposit Money
* Withdraw Money
* Mini Statement (view account details)
* PIN Generation
* Admin option to export all account details to a file
* MySQL database integration

## Technologies Used

* Python
* MySQL
* PyMySQL Library
* Regular Expressions (re module)

## Requirements

Install the required library before running the program:

```
pip install pymysql
```

## Database Setup

Create a database and table in MySQL before running the program.

```
CREATE DATABASE banking;

USE banking;

CREATE TABLE accounts (
    acc_num INT PRIMARY KEY,
    name VARCHAR(50),
    email VARCHAR(50),
    balance FLOAT,
    pin INT
);
```

## How to Run

1. Clone the repository or download the project.
2. Open the project folder.
3. Run the Python file:

```
python banking_management.py
```

## Project Structure

```
banking-management-system/
│
├── banking_management.py
└── README.md
```

## Author

**Bhoomika**

## Output Example

```
*************************************************
        Welcome To Banking Management
*************************************************

---- Choose Your Option ----
1. Account Creation
2. Deposit
3. Withdrawal
4. Mini Statement
5. Pin Generation
6. Get all Details
7. Exit
```
