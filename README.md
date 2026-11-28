# 🏨 Hotel Booking & Management System

A full-stack web app for managing a hotel restaurant's **tables** and **food menu**. The backend is built with **Java** and **Spring Boot** and gives REST APIs. The web page uses these APIs to show the data and to add new tables and menu items.

🔗 **Live Demo:** [hotel-app-ttrv.onrender.com](https://hotel-app-ttrv.onrender.com)

> ⏳ **Note:** The app is hosted on Render's free plan, so the first load can take up to a minute while the server wakes up.

---

## 🎯 How to Use

1. Open the live demo.
2. **Tables Management:** see all tables, then add a new one with a table number, a capacity and a status (Available or Reserved).
3. **Food Menu:** see all dishes, then add a new item with a name, a price and a category.
4. Click **Save**. The new entry appears in the list.

---

## ✨ Features

- 🍽️ **Tables management:** add tables and view them with their capacity and status
- 🟢🔴 **Table status:** mark a table as **Available** or **Reserved**
- 🍔 **Food menu:** add food items with a name, a price and a category
- 📋 **Live lists** loaded from the backend
- 🔗 **REST API** backend built with Spring Boot
- 🗄️ **Database storage** with Spring Data JPA
- ☁️ **Deployed on Render**

---

## 🛠️ Built With

| Technology | Purpose |
|------------|---------|
| **Java 17** | Programming language |
| **Spring Boot** | Backend framework |
| **Spring Web MVC** | REST APIs |
| **Spring Data JPA** | Database access |
| **H2 Database** | In-memory database |
| **Lombok** | Less repeated code (getters, setters, constructors) |
| **HTML, CSS, JavaScript** | Frontend dashboard |
| **Maven** | Build and dependency management |
| **Render** | Cloud hosting |

---

## 📁 Folder Structure

```
hotel-app/
├── pom.xml                                # Maven dependencies
├── mvnw / mvnw.cmd                        # Maven wrapper
└── src/
    ├── main/
    │   ├── java/com/example/hotel_app/
    │   │   ├── HotelAppApplication.java   # App entry point
    │   │   ├── controller/                # REST API controllers
    │   │   ├── service/                   # Business logic
    │   │   ├── repository/                # JPA repositories
    │   │   └── model/                     # Table and FoodItem entities
    │   └── resources/
    │       ├── application.properties     # App settings
    │       └── static/
    │           └── index.html             # Frontend dashboard
    └── test/
        └── java/com/example/hotel_app/    # Tests
```

---

## 🚀 Run Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/duddetipooja/hotel-app.git
   ```
2. Open the folder:
   ```bash
   cd hotel-app
   ```
3. Run the app:
   ```bash
   ./mvnw spring-boot:run
   ```
   On Windows:
   ```bash
   mvnw.cmd spring-boot:run
   ```
4. Open `http://localhost:8080` in your browser.

> ⚠️ You need **Java 17 or newer** installed.

---

## 🔮 Future Improvements

- Room booking with check-in and check-out dates
- Edit and delete for tables and food items
- Food ordering linked to tables
- Switch to MySQL or PostgreSQL so data is saved permanently
- Admin login

---

