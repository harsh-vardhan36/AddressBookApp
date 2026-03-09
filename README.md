# Address Book Application

A **Spring Boot-based Address Book system** built using **Test-Driven Development (TDD)**.  
The project demonstrates **clean architecture, REST API development, and incremental feature expansion** to build a scalable contact management system.

This project is part of my learning journey in **Java Full-Stack development with Spring Boot**.

---

## 📖 Overview

The Address Book Application allows users to **create, manage, search, and store contacts** using REST APIs.

The system follows a **layered architecture**:

Controller → Service → Repository → Database

The project evolves through multiple **Use Cases (UC1–UC25)** that progressively introduce:

- Contact management
- Searching and sorting
- File persistence
- Multithreading
- Database integration

---

##  Features (Use Cases)

###  UC1 – create-contact
Create a **Contact model** with attributes:
- First Name
- Last Name
- Address
- City
- State
- Zip
- Phone Number
- Email

---

### 🧩 UC2 – Add Contact to Address Book
Add contacts to an Address Book through REST API.

---

### 🧩 UC3 – Edit Existing Contact
Modify contact details stored in the Address Book.

---

### 🧩 UC4 – Delete Contact
Remove an existing contact from the Address Book.

---

### 🧩 UC5 – Prevent Duplicate Entries
Ensure contacts with the same name cannot be added multiple times.

---

### 🧩 UC6 – Multiple Address Books
Support multiple Address Books for managing different sets of contacts.

---

### 🧩 UC7 – Search Person by City or State
Find contacts belonging to a specific city or state.

---

### 🧩 UC8 – View Persons by City or State
Display a list of contacts grouped by city or state.

---

### 🧩 UC9 – Count Contacts by City or State
Count the number of contacts in a given city or state.

---

### 🧩 UC10 – Sort Contacts Alphabetically
Sort contacts based on their names.

---

### 🧩 UC11 – Sort Contacts by City, State, or Zip
Sort contacts based on location attributes.

---

### 🧩 UC12 – Write Address Book to File
Persist the Address Book data into a file.

---

### 🧩 UC13 – Read Address Book from File
Load Address Book data from stored files.

---

### 🧩 UC14 – Count Contacts in File
Calculate the total number of contacts stored in a file.

---

### 🧩 UC15 – Write Contacts to CSV File
Export contacts into a CSV file format.

---

### 🧩 UC16 – Read Contacts from CSV File
Import contacts from a CSV file.

---

### 🧩 UC17 – Write Contacts to JSON File
Store contact data in JSON format.

---

### 🧩 UC18 – Read Contacts from JSON File
Load contact data from JSON files.

---

### 🧩 UC19 – Add Contacts Using Threads
Implement multi-threading for adding contacts concurrently.

---

### 🧩 UC20 – Measure Time for Threaded Contact Addition
Evaluate performance improvement when adding contacts using threads.

---

### 🧩 UC21 – Add Multiple Contacts Using Thread Pools
Use **Thread Pools** to efficiently manage concurrent contact additions.

---

### 🧩 UC22 – Measure Thread Pool Performance
Analyze performance of thread pool execution.

---

### 🧩 UC23 – Store Address Book in Database
Persist Address Book data into a relational database.

---

### 🧩 UC24 – Retrieve Contacts from Database
Fetch contacts from the database using repository queries.

---

### 🧩 UC25 – Update Contact in Database
Modify existing contact records stored in the database.

---


s
