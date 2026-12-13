# SpendWire – Expense Tracker

SpendWire is a full-stack Expense Tracker application developed using **Spring Boot and React**. It helps users manage their daily expenses by creating, viewing, updating, deleting, and tracking expenses based on categories.

## 🚀 Technologies Used

### Backend
- Java
- Spring Boot
- Spring Data JPA
- Hibernate
- REST API
- MySQL

### Frontend
- React.js
- JavaScript
- HTML
- CSS
- Axios / Fetch API

### Tools
- Eclipse IDE
- Postman
- MySQL Workbench
- Git & GitHub

## ✨ Features

- Add new expenses.
- View all expenses.
- View expense details by ID.
- Search expenses by category.
- Update existing expenses.
- Delete expenses.
- RESTful API integration.
- React frontend integration.

## 📂 Project Structure

```text
SpendWire
│
├── src/main/java
│   └── com.example.expensetracker
│       ├── controller
│       │   └── ExpenseController.java
│       ├── model
│       │   └── ExpenseTracker.java
│       ├── repository
│       ├── service
│       └── ExpenseTrackerApplication.java
│
├── src/main/resources
│   └── application.properties
│
└── pom.xml
```

## 🔗 REST API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/expense/create` | Create a new expense |
| GET | `/expense/getExpenses` | Get all expenses |
| GET | `/expense/getExpense/{expenseId}` | Get expense by ID |
| GET | `/expense/getExpense/cat/{category}` | Get expenses by category |
| PUT | `/expense/update/{expenseId}` | Update an expense |
| DELETE | `/expense/del/{expenseId}` | Delete an expense |
| GET | `/expense
