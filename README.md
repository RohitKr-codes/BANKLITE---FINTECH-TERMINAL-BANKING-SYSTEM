# BankLite – Fintech Terminal Banking System

### BankLite Neo is a Python-based console application that simulates how modern banking systems manage accounts, transactions, and financial activity. The project demonstrates practical software engineering using clean object-oriented design, structured data storage, and a terminal-driven interface. The system allows users to create accounts, perform financial operations, track transaction history, and maintain persistent banking data across sessions.
---
## Overview
### This project was built to model a simplified banking environment while applying real development practices such as modular design, data persistence, and system logic. The application behaves like a small banking operations terminal where users interact with the system through commands.
---
## Key Features
* Account creation with unique ID
* Deposit and withdrawal operations
* Balance tracking
* Transaction history logging
* Persistent storage using JSON
* Multi-user banking simulation
* Clean modular structure using Python classes
* Input validation and safe transaction handling
---
## How the System Works
* A user creates a bank account.
* The system assigns a unique account ID.
* Users can deposit or withdraw funds.
* Every transaction is recorded in the system history.
* Data is automatically saved to the JSON database.
* When the program runs again, previous data is restored.
This allows the application to simulate real banking data persistence.
---
## Project Structure
```
banklite-fintech-terminal
│
├ banklite_fintech_terminal.py
├ bank.json
├ BankLite_Console_Banking_System.ipynb
└ README.md
```
---
## Running the Project
#### Install Python, then run:
```
python banklite_fintech_terminal.py
The banking terminal will start in the console.
```

---
#### Example Operations
The system supports operations such as:

* Create a new account
* Deposit funds
* Withdraw funds
* View account balance
* Check transaction history
---
## Technologies Used

* Python
* Object-Oriented Programming (OOP)
* JSON Data Storage
* Command Line Interface
---
## Design Approach
The project is structured around two core components:

### #Account Class
* Handles account operations and transaction tracking.

### #Bank System
* Manages multiple accounts and controls system-level operations.

---
## Learning Outcomes
This project demonstrates:

* Data modeling
* Program structure design
* File handling and persistence
* Financial logic implementation
* Building real-world style applications using Python
---
## Future Enhancements
Planned improvements for the system:

* Credit score simulation
* Interactive CLI dashboard
* Analytics for banking network activity
---
## Author

### Rohit Kumar Rai
#### Computer Science Engineer
##### Focused on building practical systems and solving real-world problems through software.
