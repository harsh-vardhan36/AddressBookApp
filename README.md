# 📒 Address Book Application

A **Spring Boot based Address Book system** built using **Test-Driven Development (TDD)**.  
The project demonstrates **clean architecture, REST API design, and incremental feature development** for managing contacts.

This project is part of my learning journey in **Java Full-Stack development with Spring Boot**.

---

# 📖 Overview

The Address Book Application allows users to **create and manage contacts through REST APIs**.  
The project follows a **layered architecture (Controller → Service → Repository)** to keep the system scalable and maintainable.

The system will progressively evolve with features like:

- Contact management
- Search and sorting
- File storage
- Multithreading
- Database integration

---

# 🚀 Implemented Features

### ✅ UC1 – Create Contact

- Implemented the **Contact domain model**
- Stores basic contact details:
  - First Name
  - Last Name
  - Address
  - City
  - State
  - Zip
  - Phone Number
  - Email
- Added **JUnit tests** to verify contact creation.

---

### ✅ UC2 – Add Contact to Address Book

- Added REST API to insert contacts into an Address Book.

**Endpoint**
