# Library Management System Database

## Overview
This project is a relational database system designed to manage a library's book inventory, publishers, authors, branches, book copies, borrowers, and loan records. It provides an organized way to store and retrieve library data efficiently.

## Features
- Stores detailed information about books and their publishers
- Supports multiple authors for each book
- Manages multiple library branches
- Tracks copies of books available at each branch
- Keeps track of borrowers and their loan history

## Database Schema
### Tables
- **Publisher**: Contains publisher details like name, address, and phone number.
- **Book**: Information about books including title and associated publisher.
- **Book Authors**: Links books to their respective authors.
- **Library Branch**: Details of various branches of the library.
- **Book Copies**: Stock information of books present at each branch.
- **Borrower**: Information about people who borrow books.
- **Book Loans**: Records of books loaned out to borrowers along with due dates.

## Getting Started
### Prerequisites
- MySQL or a compatible SQL database server
- SQL client (e.g., MySQL Workbench, phpMyAdmin, or command line)

### Installation and Setup
1.  **Create the database and tables:** Run the `sql-project.sql` script in your SQL environment to create the database and tables.
2.  **Import Data:** Import the data from the CSV files into corresponding tables:
    - `publisher.csv`
    - `books.csv`
    - `authors.csv`
    - `library-branch.csv`
    - `book-copies.csv`
    - `borrower.csv`
    - `book-loans.csv`

You can use SQL commands like `LOAD DATA INFILE` or your client’s import functionality.

## Directory Structure
```
/ (project root)
|-- sql-project.sql          # SQL setup script
|-- publisher.csv            # Publisher data
|-- books.csv                # Books data
|-- authors.csv              # Authors of books
|-- library-branch.csv       # Library branches
|-- book-copies.csv          # Book copies in branches
|-- borrower.csv             # Borrower data
|-- book-loans.csv           # Book loans data
|-- README.md                # Project overview and setup instructions
|-- Library-PPT-1.pptx       # Project presentation (optional)
```

## Usage
- Use the provided SQL script to set up the schema.
- Import CSV data to populate tables.
- Develop queries or applications on top of this database for managing library operations.
