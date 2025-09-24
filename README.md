# Campus Course & Records Manager (CCRM)

The **Campus Course & Records Manager (CCRM)** is a console-based Java SE application that provides a structured way to manage students, courses, enrollments, grades, and transcripts in an academic institute. It is designed as a learning project to demonstrate Java programming concepts, Object-Oriented Programming (OOP) principles, and modern Java APIs while offering practical features that mimic real-world systems.

## Features
- **Student Management**: Create, update, list, and deactivate students. Generate student profiles and transcripts.
- **Course Management**: Create, update, and list courses with attributes such as code, title, credits, instructor, semester, and department. Filter courses using Stream API.
- **Enrollment & Grading**: Enroll or unenroll students, apply credit rules, record grades, compute GPA, and generate transcripts.
- **File Operations**: Import/export student and course data from CSV-like files, perform backups using NIO.2, and use recursion to calculate directory sizes.
- **Menu-driven CLI**: Easy navigation through all operations using Java’s decision and looping constructs.

## Technical Highlights
- Built with **Java SE 17+**.
- Organized into clear packages (`edu.ccrm.domain`, `edu.ccrm.service`, `edu.ccrm.io`, `edu.ccrm.util`, `edu.ccrm.cli`).
- Demonstrates OOP pillars: **Encapsulation, Inheritance, Abstraction, and Polymorphism**.
- Implements **Singleton** (AppConfig) and **Builder** design patterns.
- Uses **Enums** for Semester and Grade representation.
- Functional programming with **lambdas, comparators, and Stream API**.
- Includes **custom exceptions** to handle errors such as duplicate enrollments or exceeding credit limits.
- Demonstrates advanced Java I/O using **NIO.2** APIs.

## How to Run
1. Ensure JDK 17+ is installed.
2. Clone the repository and navigate to the project folder.
3. Compile and run:
   ```bash
   javac -d out $(find src/main/java -name "*.java")
   java -cp out edu.ccrm.cli.Main
   ```
4. Use the menu to manage students, courses, enrollments, and backups.

## Deliverables
- Source code with organized packages.
- `README.md` and `USAGE.md` with instructions.
- `resources/` folder with sample CSV files.
- `screenshots/` folder (to be filled with installation and run captures).

---

This project demonstrates how academic requirements can be transformed into a working software solution while showcasing core and advanced Java programming skills.
