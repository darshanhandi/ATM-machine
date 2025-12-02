🏦 ATM Machine Project — README
📌 Project Overview

This project is a console-based ATM System built using pure Java with an Object-Oriented Programming (OOP) approach.
It demonstrates how different classes work together to simulate ATM operations such as authentication, balance checks, deposits, withdrawals, and transaction recording.

📁 Project Structure
├── Account.java
├── ATM.java
├── Bank.java
├── Transaction.java
└── User.java


Each file plays a specific role in the system, following clean OOP design principles.

📄 File Descriptions & Concepts
1. Account.java
Represents an individual bank account.
Stores balance, account number, linked user, etc.
Contains methods to deposit, withdraw, and check balance.
Ensures encapsulation by restricting direct access to balance.
Demonstrates use of getter/setter and basic validation.

2. ATM.java
Acts as the user interface (console logic) for interacting with the system.
Shows menu options (Check Balance, Deposit, Withdraw, etc.)
Authentication flow (PIN entry, user verification)
Coordinates between User, Bank, and Account classes
Demonstrates control flow, loops, and exception handling (if implemented)

4. Bank.java
Represents a simplified bank system.
Stores a list of accounts or users
Provides lookup methods (e.g., find account by number)
Handles account creation and validation
Demonstrates collection handling and management of multiple objects

4. Transaction.java
Represents a record of a financial action.
Stores transaction type (deposit, withdrawal, etc.)
Stores amount, timestamp, and related account
Allows ATM and Account classes to log user history
Demonstrates creating custom data models

5. User.java

Represents the human user of the system.
Stores username, PIN, or user-related details
Linked to an Account object
Handles PIN verification
Demonstrates authentication and OOP association (“User has an Account”)

🧠 Core Concepts Used
✔ Object-Oriented Programming
Classes & Objects: Each file represents a real-world entity.
Encapsulation: Sensitive data (PIN, balance) is hidden within classes.
Association & Composition: User ↔ Account ↔ Bank relationships.
Abstraction: ATM class interacts with high-level operations.

✔ Data Handling
Safe deposit/withdraw operations
Tracking transactions
Validating input
✔ System Flow Logic
Logging in using a PIN
Navigating menu options
Performing operations until exit

✔ Scalabilit
The project structure makes it easy to add features like:
Multiple accounts per user
File/database storage
ATM receipts
Transaction history UI
Interest calculations

🚀 How to Run

Compile all .java files

Run the ATM class

Interact through console menus
