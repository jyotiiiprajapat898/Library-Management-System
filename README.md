# Library Management System

A simple **Library Management System built using Python** that allows users to explore available books, issue books, return previously issued books, and calculate fines for late submissions.

This project uses Python's built-in data structures and the `datetime` module to manage basic library operations through a command-line interface.

## Features

- **User Registration:** Collects user details such as name, contact number, and address for new users.
- **Existing User Identification:** Identifies existing users and retrieves their issued book information.
- **Book Categories:** Books are organized into four different categories:
  - Fiction & Literature
  - Indian Classics & History
  - Mystery & Adventure
  - Non-Fiction & Biography
- **Book Availability:** Displays book names, authors, and available stock.
- **Book Issuing:** Allows users to select and issue books from the available collection.
- **Stock Management:** Automatically decreases available stock when a book is issued.
- **Book Return:** Allows existing users to return previously issued books.
- **Due Date Tracking:** Displays the due date and calculates the number of late days.
- **Fine Calculation:** Calculates late submission fines at ₹5 per day.
- **Multiple Book Selection:** Allows users to select more than one book during a session.

## Technologies Used

- Python 3
- datetime module
- Python Lists and Dictionaries
- Loops and Conditional Statements

## Project Structure

```text
Library-Management-System/
│
├── library.py
└── README.md
```

## Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/Library-Management-System.git
```

### 2. Navigate to the Project Directory
