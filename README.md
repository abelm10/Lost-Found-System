# Campus Lost & Found System

A Java desktop application for managing lost and found items on campus.  
This project demonstrates the use of **Object-Oriented Programming (OOP)**, **JDBC**, **MySQL database integration**, and a **Swing-based graphical user interface**.

The system allows users to record lost items, view stored records, and update item status through a simple GUI.

---

## Features

- Add new lost or found items
- View all stored items
- Mark items as returned
- MySQL database integration using JDBC
- Simple GUI built with Java Swing

---

## Technologies Used

- Java
- Java Swing (GUI)
- JDBC
- MySQL
- VS Code

---

## Project Structure

```
LostFoundSystem
│
├── DBConnection.java      # Handles database connection
├── Item.java              # Model class representing an item
├── ItemDAO.java           # Data Access Object for database operations
├── Main.java              # Entry point of the application
├── MainFrame.java         # Swing GUI implementation
│
└── mysql-connector-j-9.6.0.jar
```

---

## Database Setup

### 1. Create Database

```sql
CREATE DATABASE lost_found_db;
USE lost_found_db;
```

### 2. Create Table

```sql
CREATE TABLE items (
    id INT AUTO_INCREMENT PRIMARY KEY,
    item_name VARCHAR(100),
    description VARCHAR(200),
    location VARCHAR(100),
    type VARCHAR(20),
    status VARCHAR(20),
    date_reported DATE
);
```

---

## Running the Project

### 1. Compile the project

```bash
javac -cp ".;mysql-connector-j-9.6.0.jar" *.java
```

### 2. Run the program

```bash
java -cp ".;mysql-connector-j-9.6.0.jar" Main
```

The application window will open with options to:

- Add Item
- View Items
- Mark Returned
- Exit

---

## OOP Concepts Demonstrated

This project uses several core Object-Oriented Programming concepts:

- **Encapsulation**  
  Item attributes are private and accessed through getter methods.

- **Abstraction**  
  Database operations are handled in `ItemDAO`, separating database logic from UI.

- **Modular Design**  
  Each class has a specific responsibility:
  - Database connection
  - Data model
  - Database operations
  - GUI interface

---

## Example Workflow

1. Launch the application.
2. Click **Add Item** and enter item details.
3. Click **View Items** to display stored records.
4. Click **Mark Returned** to update the item status.
5. Click **Exit** to close the application.

---

## Possible Future Improvements

- Display items in a **JTable instead of console output**
- Add **search functionality**
- Add **delete item feature**
- Improve GUI styling
- Add **user authentication**

---


This project is for educational purposes.

Abel Mathews, Aliya Zuha 
