
---

# 📌 To-Do Web App (React + Spring Boot + MySQL)

A full-stack **To-Do Management Application** built using **React** for the frontend and **Java Spring Boot** for the backend, with **MySQL** for data storage.
The application allows users to manage tasks with priority, status, deadlines, filtering, and sorting functionalities.

---

## 🚀 Features

### 🔐 Authentication

* User **Signup**
* User **Login**
* Protected routes for authenticated users
* JSON Web Token (JWT) based authentication (if implemented)

---

### 📝 Task Management

Users can perform full CRUD on tasks:

#### ✔ Add Task

Each task contains:

* **Description**
* **Urgency/Priority** → `urgent`, `normal`, `do when time allows`
* **Status** → `done`, `in progress`, `not started yet`, `missed deadline`
* **Deadline** → Date & time

#### ✏ Update Task

Users can update any task details.

#### ❌ Remove Task

Delete a task permanently.

---

### 🔎 Sort & Filter

#### 🔽 Sorting Options

Sort tasks by:

* Priority
* Status
* Deadline

#### 🔍 Filtering Options

Filter tasks by:

* Priority
* Status
* Deadline range (if implemented)

---

## 🛠️ Tech Stack

### ⚛️ Frontend

* **React.js**
* React Router
* Axios for API calls
* TailwindCSS / CSS (depending on your setup)

### ☕ Backend

* **Java Spring Boot**
* Spring Web
* Spring Data JPA
* Spring Security (if JWT enabled)

### 🗄 Database

* **MySQL**
* JPA/Hibernate ORM

---

## 📂 Project Structure

### Frontend (React)

/client
┣ 📁 src
┃ ┣ components/
┃ ┣ pages/
┃ ┣ services/axios.js
┃ ┗ App.js

### Backend (Spring Boot)

/server
┣ src/main/java/...
┃ ┣ controller/
┃ ┣ service/
┃ ┣ repository/
┃ ┗ model/
┣ src/main/resources/application.properties

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/todo-app.git
cd todo-app
```

---

### 2️⃣ Backend Setup (Spring Boot)

```bash
cd server
mvn install
mvn spring-boot:run
```

#### Configure MySQL in `application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/todo_app
spring.datasource.username=your_mysql_user
spring.datasource.password=your_mysql_password
spring.jpa.hibernate.ddl-auto=update
```

---

### 3️⃣ Frontend Setup (React)

```bash
cd client
npm install
npm start
```

---

## 🔗 API Endpoints (Sample)

### Auth

| Method | Endpoint           | Description |
| ------ | ------------------ | ----------- |
| POST   | `/api/auth/signup` | Create user |
| POST   | `/api/auth/login`  | Login user  |

### Tasks

| Method | Endpoint          | Description   |
| ------ | ----------------- | ------------- |
| POST   | `/api/tasks`      | Add new task  |
| GET    | `/api/tasks`      | Get all tasks |
| PUT    | `/api/tasks/{id}` | Update task   |
| DELETE | `/api/tasks/{id}` | Delete task   |

---

## 🎨 UI Preview (Optional)

*Add screenshots here if you have them.*

---

## 🤝 Contribution

Pull requests are welcome!
Open an issue for bugs, suggestions, or improvements.

---

## 📜 License

This project is licensed under the MIT License.

---

