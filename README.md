## 🧾 README.md (for Dockerized Project)

````markdown
# 🎓 Student Management System (Spring Boot + MySQL + Docker)

A **Student Management REST API** built using **Spring Boot**, **MySQL**, and **Docker**, featuring:
- Full CRUD operations
- Pagination and sorting
- Search functionality
- Field validation
- Swagger UI integration
- Complete containerization using Docker Compose

---

## 🚀 Features

✅ Manage Students (Add, View, Update, Delete)  
✅ Pagination & Sorting for `GET /api/students`  
✅ Search by **name** or **course**  
✅ Field validation (email format, not null, age > 18)  
✅ Integrated Swagger UI (`springdoc-openapi`)  
✅ MySQL + Spring Boot app fully containerized with **Docker Compose**

---

## 🧩 Technologies Used

| Component | Technology |
|------------|-------------|
| Backend | Spring Boot (Java 17) |
| Database | MySQL 8 |
| Build Tool | Maven |
| API Docs | Swagger UI (Springdoc OpenAPI) |
| Containerization | Docker, Docker Compose |
| Validation | Jakarta Bean Validation |

---

## ⚙️ Setup & Run (Using Docker)

### 1️⃣ Prerequisites
Make sure you have installed:
- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- [Git](https://git-scm.com/downloads)

---

### 2️⃣ Clone the Repository
```bash
git clone https://github.com/lakshanravindu21/student_management_docker.git
cd student_management_docker
````

---

### 3️⃣ Build and Run Containers

```bash
docker-compose up --build
```

🧱 This will:

* Start a **MySQL container**
* Build and start your **Spring Boot app container**

Once everything is up, you can access:

* **API:** [http://localhost:8080/api/students](http://localhost:8080/api/students)
* **Swagger UI:** [http://localhost:8080/swagger-ui.html](http://localhost:8080/swagger-ui.html)
* **MySQL DB:** localhost:3307 (user: root, password: root)

---

### 4️⃣ Stop Containers

```bash
docker-compose down
```

To also remove volumes (database data):

```bash
docker-compose down -v
```

---

## 🧠 Application Properties

```properties
spring.datasource.url=jdbc:mysql://mysql:3306/studentdb?allowPublicKeyRetrieval=true&useSSL=false&serverTimezone=UTC
spring.datasource.username=root
spring.datasource.password=root
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQL8Dialect
springdoc.api-docs.enabled=true
springdoc.swagger-ui.path=/swagger-ui.html
server.port=8080
```

---

## 🐳 Docker Compose Configuration

```yaml
version: '3.8'

services:
  mysql:
    image: mysql:8.0
    container_name: mysql-container
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: studentdb
    ports:
      - "3307:3306"
    networks:
      - student-net
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 10s
      timeout: 5s
      retries: 5

  student-management-app:
    build: .
    container_name: student-management-app
    depends_on:
      mysql:
        condition: service_healthy
    ports:
      - "8080:8080"
    environment:
      SPRING_DATASOURCE_URL: jdbc:mysql://mysql:3306/studentdb?allowPublicKeyRetrieval=true&useSSL=false&serverTimezone=UTC
      SPRING_DATASOURCE_USERNAME: root
      SPRING_DATASOURCE_PASSWORD: root
      SPRING_JPA_HIBERNATE_DDL_AUTO: update
    networks:
      - student-net

networks:
  student-net:
    driver: bridge
```

---

## 🔗 API Endpoints

| Method     | Endpoint                               | Description                                  |
| ---------- | -------------------------------------- | -------------------------------------------- |
| **GET**    | `/api/students`                        | Get all students (with pagination & sorting) |
| **GET**    | `/api/students/{id}`                   | Get student by ID                            |
| **POST**   | `/api/students`                        | Add a new student                            |
| **PUT**    | `/api/students/{id}`                   | Update student by ID                         |
| **DELETE** | `/api/students/{id}`                   | Delete student by ID                         |
| **GET**    | `/api/students/search?name={name}`     | Search students by name                      |
| **GET**    | `/api/students/search?course={course}` | Search students by course                    |

---

## 🧪 API Testing (Postman)

You can import your API endpoints into **Postman** and test the CRUD functionality.

### Example JSON for POST request:

```json
{
  "name": "John Doe",
  "email": "john.doe@gmail.com",
  "age": 22,
  "course": "Software Engineering"
}
```

### Example Query Parameters:

* `/api/students?page=0&size=5&sort=name,asc`
* `/api/students/search?name=John`
* `/api/students/search?course=Computer Science`

---

## 🧱 Validation Rules

| Field      | Rule                       |
| ---------- | -------------------------- |
| **name**   | Cannot be null or blank    |
| **email**  | Must be valid email format |
| **age**    | Must be greater than 18    |
| **course** | Cannot be null or blank    |

---

## 🧾 License

This project was developed for academic purposes — part of the **Spring Boot REST API assignment** with Docker integration.

---

## 👨‍💻 Developer

**👤 Galathura Nekathige Ravindu Lakshan**
📧 [rlgalathura@gmail.com](mailto:rlgalathura@gmail.com)
🪪 Student ID: ICT/21/880
🎓 University of Sri Jayewardenepura – Faculty of Technology
