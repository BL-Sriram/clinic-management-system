# Clinic Management System

A console-based **Clinic Management System** built with Core Java, designed to manage clinic operations including doctor management, patient registration, and appointment booking.

---

## 🏥 Overview

This project simulates the day-to-day operations of a clinic through a role-based console application. It supports two roles:

- **Clinic Admin** — manages doctors and bulk data imports
- **Front Desk Executive** — handles patient registrations and appointment bookings

---

## ✨ Features

### Admin Panel
- Doctor registration (manual entry)
- Bulk doctor import via CSV
- View all registered doctors

### Front Desk Panel
- Patient registration with mobile number validation
- Duplicate patient prevention
- Appointment booking with specialization and shift filtering
- View all registered patients

### Logging
- Functional audit logging for business events
- Error and security logging
- Log4j2 integration for professional logging

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Java 17+ | Core language |
| OOP | Application design |
| Java Collections | Data storage (ArrayList, List) |
| Java Stream API | Doctor/patient filtering |
| File I/O | CSV bulk import |
| OpenCSV | CSV parsing library |
| Regex | Mobile number validation |
| Log4j2 | Professional logging |
| Git + GitHub | Version control |

---

## 📁 Project Structure

```
clinic-management-system/
└── ClinicOpsApp/
    └── src/
        └── com/bridgelabz/clinicops/
            ├── ClinicApp.java          # Entry point
            ├── menu/
            │   ├── AdminMenu.java      # Admin role menu
            │   └── FrontDeskMenu.java  # Front desk role menu
            ├── model/
            │   ├── Doctor.java         # Doctor entity
            │   ├── Patient.java        # Patient entity
            │   ├── Appointment.java    # Appointment entity
            │   ├── Shift.java          # Shift enum (MORNING/EVENING/BOTH)
            │   └── Specialization.java # Specialization enum
            └── util/
                ├── ScannerHelper.java  # Input utilities
                ├── FileHandler.java    # CSV file processing
                └── AuditLogger.java    # Logging utility
```

---

## 🚀 Getting Started

### Prerequisites
- Java 17 or higher
- IntelliJ IDEA / Eclipse
- Maven (for dependency management)

### Clone the Repository

```bash
git clone https://github.com/BL-Sriram/clinic-management-system.git
cd clinic-management-system
```

### Run the Application

Open the project in IntelliJ IDEA and run `ClinicApp.java`, or compile manually:

```bash
javac ClinicApp.java
java ClinicApp
```

---

## 💻 Sample Console Output

```
******* Welcome to TownClinic *******

-----******* MAIN MENU *******-----
1. Clinic Admin
2. Front Desk Executive
3. Exit

Enter your choice:
```

```
----- CLINIC ADMIN MENU -----
1. Doctor Data Entry
2. Bulk Data Entry
3. Display Doctors
4. Logout
```

```
----- FRONT DESK EXECUTIVE MENU -----
1. Patient Registration
2. Book Appointment
3. View Patients
4. Logout
```

---

## 📋 Use Cases Implemented

| UC | Description |
|---|---|
| UC1 | Console-based role selection menu |
| UC2 | Manual doctor data entry |
| UC3 | Refactored doctor management with OOP |
| UC4 | Enums for specialization and shift |
| UC5 | Bulk doctor import from CSV |
| UC6 | OpenCSV library integration |
| UC7 | Patient registration with auto-ID |
| UC8 | Prevent duplicate patient registration |
| UC9 | Appointment booking with slot allocation |
| UC10 | Specialization-based appointment filtering |
| UC11 | Shift-aware appointment booking |
| UC12 | Audit logging infrastructure |
| UC13 | Functional audit logging |
| UC14 | Error and security logging |
| UC15 | Log4j2 migration |

---

## 📚 Concepts Covered

- Object-Oriented Programming (Encapsulation, Composition, Abstraction)
- Java Collections Framework (ArrayList, List)
- Java Stream API (`filter`, `anyMatch`, `findFirst`)
- File Handling (BufferedReader, FileReader, Try-with-Resources)
- Regular Expressions (Indian mobile number validation)
- Exception Handling
- Logging Frameworks (Log4j2)
- Modular Design & Single Responsibility Principle
- Enum usage for fixed domain values
- Generics

---

## 🔮 Future Enhancements

- [ ] MySQL / PostgreSQL database integration
- [ ] Spring Boot REST APIs
- [ ] JWT Authentication & Spring Security
- [ ] Appointment cancellation and rescheduling
- [ ] Doctor availability calendar
- [ ] Email / SMS notifications
- [ ] Patient medical history tracking
- [ ] Dashboard UI (React / Angular)
- [ ] Docker containerization
- [ ] Microservices architecture

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m "feat: add your feature"`
4. Push to the branch: `git push origin feature/your-feature`
5. Open a Pull Request to `dev`

---

## 👤 Author

**Sriram J**
- Java Developer
- GitHub: [@BL-Sriram](https://github.com/BL-Sriram)

---

## ⭐ Support

If you found this project helpful, please give it a ⭐ on GitHub!

---

*This project is developed for educational and learning purposes.*
