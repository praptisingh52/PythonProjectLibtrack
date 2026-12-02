# 📚PythonProjectLibtrack
A Library Management System built using Python


## 1. Project Overview

LibTrack is a menu-driven Library Management System developed using Python. It is designed to simplify basic library operations such as managing books, issuing and returning books, searching records, and tracking book availability.

The project uses CSV file handling to store records, allowing data to remain saved even after the program is closed.

## 2. Key Features

- **Book Management:** Add, remove, view, and search for books.
- **Book Search:** Search books using Book ID, title, or author name.
- **Issue Books:** Issue available books to users.
- **Return Books:** Manage returned books and track overdue fines.
- **Fine Calculation:** Calculate fines for late book returns.
- **Reservation System:** Maintain a reservation queue when books are unavailable.
- **Library Reports:** Generate reports for low-stock books and frequently issued books.
- **Data Storage:** Store library records using CSV files.

## 3. How the Project Works

- The program displays a menu through which users can select different library operations.
- Functions are used to perform specific tasks such as adding books, issuing books, and calculating fines.
- CSV files are used to read and save book, loan, and reservation records.
- The program checks book availability before allowing an issue.
- A reservation queue manages requests for books that are currently unavailable.
- The main function keeps the menu running until the user selects the Exit option.

## 4. Files Used

The project uses the following files:

- `Libtrack.py` – Main Python program containing the library management operations.
- `books.csv` – Stores book records.
- `loans.csv` – Stores book issue and return records.
- `reservations.csv` – Stores reservation records.

*The CSV files are created automatically when required.*

## 5. Technologies and Concepts Used

**Programming Language:** Python

**Python Concepts:**
- Variables and Data Types
- Conditional Statements (if-else)
- Loops
- Lists and Dictionaries
- Functions
- File Handling
- CSV Module
- Exception Handling
- Date and Time Operations

## 6. Testing and Validation

The program was tested using different inputs and operations to check its functionality.

- Checked book addition and duplicate Book ID validation.
- Tested searching and viewing book records.
- Checked book availability before issuing.
- Tested the return process and overdue fine calculation.
- Verified reservation queue functionality.
- Tested invalid inputs to ensure the program handles errors appropriately.

## 7. Learning Outcomes

Through this project, I gained practical experience in Python programming and learned how to:

- Apply programming concepts to solve real-world problems.
- Organise code using functions.
- Work with CSV files for data storage.
- Handle invalid inputs and exceptions.
- Develop a menu-driven application.

## 8. How to Run the Project

1. Install Python on your system.
2. Download or clone this repository.
3. Open the project folder in your terminal.
4. Run the following command:

```bash
Libtrack.py
```

## 9. Author

**Prapti Singh**

B.Tech – Computer Science and Engineering

