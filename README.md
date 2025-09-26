# Quiz Application Backend 🎯

A Spring Boot backend application for managing and playing quizzes.  
This project provides REST APIs for questions, quizzes, and submissions.  
It is built with **Java, Spring Boot, Maven, and JPA (MySQL)**.

---

## 🚀 Features
- Add, update, and retrieve quiz questions
- Generate quizzes dynamically from the database
- Submit answers and calculate score
- Layered architecture: Controller → Service → DAO → Model
- Built with Spring Boot for scalability and easy deployment

---

## 🛠️ Tech Stack
- **Language:** Java (JDK 17 or above recommended)
- **Framework:** Spring Boot
- **Build Tool:** Maven
- **Database:** MySQL
- **ORM:** Spring Data JPA
- **Testing:** JUnit,Postman

---

## 📂 Project Structure
Quizapp/
├── src/main/java/com/Telusko/Quizapp
│ ├── Controller/ # REST controllers (Quiz, Questions)
│ ├── Service/ # Business logic
│ ├── dao/ # Data access layer
│ ├── model/ # Entity classes
│ └── QuizappApplication.java # Main entry point
├── src/main/resources
│ └── application.properties # App configuration
├── pom.xml # Maven dependencies
