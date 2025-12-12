Bike Rental Management System – Backend
A Spring Boot backend for managing bike rentals, including user authentication, vehicle management, bookings, and admin features.
Built with Spring Boot 3, JWT, Spring Security, MySQL, and Spring Data JPA.

🚀 Features
User Registration & Login (JWT Authentication)
Add, Update & View Vehicles
Book Bikes & View Booking History
Reorder Past Bookings
User Profile Update (with image upload)
Admin: View Vehicles by Status (Booked / Not Booked)
“Send Us a Message” support endpoint

🛠️ Tech Stack
Java 17+ (Project sets <java.version>23</java.version>)
Spring Boot 3.3.x
Spring Security + JWT
Spring Data JPA (Hibernate)
MySQL
Maven (wrapper included)

📁 Project Structure
src/
  main/
    java/com/streamline/bikerental/
      controller/      # API endpoints
      service/         # Business logic
      model/           # Entities
      repository/      # DB repositories
      security/        # JWT + security config
    resources/
      application.properties
pom.xml
mvnw / mvnw.cmd

⚙️ Configuration
Edit application.properties:

spring.datasource.url=jdbc:mysql://localhost:3306/Bikerental
spring.datasource.username=root
spring.datasource.password=root

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

jwt.secret=your-secret-key
spring.servlet.multipart.max-file-size=5MB
spring.servlet.multipart.max-request-size=5MB

🔐 Recommended for Production
Override credentials & JWT secret:
export SPRING_DATASOURCE_USERNAME=myuser
export SPRING_DATASOURCE_PASSWORD=mypass
export JWT_SECRET=mysecuresecret

▶️ Running the Project
Using Maven Wrapper (recommended)
./mvnw clean package
./mvnw spring-boot:run

Or run the packaged jar
java -jar target/*.jar
📡 API Endpoints (Important)
Authentication
Method	Endpoint	Description
POST	/login	Login with email & password
Users
Method	Endpoint	Description
POST	/api/v1/users	Create/Register user
PUT	/api/v1/users/update/{userId}	Update profile + upload image
Vehicles
Method	Endpoint	Description
GET	/api/v1/vehicles	List all vehicles
GET	/api/v1/vehicles/admin/status/booked	Admin view – booked
GET	/api/v1/vehicles/admin/status/notBooked	Admin view – available
Bookings
Method	Endpoint	Description
POST	/api/v1/bookings	Create booking
GET	/api/v1/bookings/current	View user’s current bookings
POST	/api/v1/bookings/reorder/{id}	Reorder booking
🧪 Example API Usage (cURL)
Login
curl -X POST "http://localhost:8080/login" \
  -d "email=user@example.com" \
  -d "password=password"
Access protected API
curl -H "Authorization: Bearer <token>" \
  http://localhost:8080/api/v1/bookings/current

📌 Notes
Hibernate auto-creates tables due to ddl-auto=update
Do not keep JWT secret in source code
Increase upload limit in application.properties if needed
Use Postman or Swagger for easier API testing
