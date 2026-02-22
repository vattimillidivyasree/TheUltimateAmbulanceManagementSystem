# 🚑 Ambulance Management System

The Ambulance Management System is a web-based application developed on the Java platform to efficiently manage ambulance services. 

This system allows patients to book ambulances, drivers to manage requests, and administrators to control overall operations through a centralized dashboard.

The project is developed and managed using Eclipse Neon IDE.

---

## 📌 Project Overview

The main objective of this application is to improve coordination in emergency medical transportation. It provides a structured digital system to handle ambulance booking, driver assignment, and administrative monitoring.

The application is designed to run smoothly with proper session handling and role-based access control.

---

## 🛠 Technology Stack

**Frontend**
- HTML5  
- CSS  
- Bootstrap  
- JavaScript  
- AJAX  

**Backend**
- Java  
- Servlets  
- JSP (Java Server Pages)  

**Database**
- MySQL  

**Additional Integration**
- Email API (for notifications)  
- JDBC (Java Database Connectivity)  

**IDE Used**
- Eclipse Neon  

**Server**
- Apache Tomcat  

---

## 📂 Project Structure

```
TheUltimateAmbulanceManagementSystem/
│
├── src/                # Java source files (Servlets, business logic)
├── WebContent/         # JSP pages, HTML, CSS, Bootstrap, JS files
├── Database/           # MySQL database scripts
├── build/              # Compiled class files
├── .classpath          # Eclipse configuration
├── .project            # Eclipse project file
├── .settings/          # Eclipse IDE settings
└── README.md
```

---

## ✨ System Modules

### 👤 Patient Module
- User Registration & Login
- Book Ambulance
- View Booking Status
- Manage Profile
- Change Password

### 🚑 Driver Module
- Driver Registration & Login
- View Assigned Requests
- Update Trip Status
- Profile Management

### 🏥 Admin Module
- Secure Admin Login
- Manage Patients
- Manage Drivers
- Approve Ambulance Requests
- View Reports
- Monitor System Activities

---

## ⚙️ Key Functionalities

- Role-based authentication (Admin / Driver / Patient)
- Secure session management
- Database-driven dynamic content
- Email notification integration
- Responsive UI using Bootstrap
- Asynchronous request handling using AJAX

---

## 🚀 How to Run the Project

### 1️⃣ Requirements

- Java JDK 8 or above
- Eclipse Neon IDE
- Apache Tomcat Server
- MySQL Database

---

### 2️⃣ Import Project into Eclipse

1. Open Eclipse
2. Click **File → Import**
3. Select **Existing Projects into Workspace**
4. Choose the project folder
5. Click Finish

---

### 3️⃣ Configure Tomcat Server

1. Add Apache Tomcat server in Eclipse
2. Right-click the project
3. Select **Run As → Run on Server**
4. Choose Tomcat Server

---

### 4️⃣ Database Configuration

1. Create a MySQL database
2. Import SQL file from the `Database` folder
3. Update database credentials inside the database connection file in `src/`

Example:
```
DatabaseConnection.java
```

Update:
- Database URL
- Username
- Password

---

## 🔐 Security Features

- Role-based access control
- Session tracking using Servlets
- Secure login system
- Password management functionality

---

## 📈 Future Enhancements

- Real-time GPS tracking
- Online payment integration
- SMS notification system
- Mobile responsive enhancement
- Advanced reporting dashboard

---

## 👩‍💻 Author

Developed as a Java-based web application project focusing on ambulance service coordination and emergency management.

If you found this project helpful, consider giving it a ⭐ on GitHub.
