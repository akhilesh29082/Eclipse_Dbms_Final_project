# 🏨 Hostel Management System

A full-stack web application developed using **Java (JSP & Servlets)** and **Oracle Database** to manage hostel operations efficiently.

---

## 📌 Project Overview

This system provides a centralized dashboard to manage:
- Students
- Rooms
- Room Allocations
- Fee Payments
- Complaints

It simplifies hostel administration with a clean UI and structured backend logic.

---

## 🛠 Tech Stack

- **Frontend:** JSP, HTML, CSS
- **Backend:** Java Servlets
- **Database:** Oracle DB
- **Server:** Apache Tomcat 11
- **Connectivity:** JDBC
- **PDF:** iText Library

---

## 📂 Project Structure
                                                                                                                                          
Hostel1/                                                                                                                                          
│                                                                                                                                          
├── src/main/java/                                                                                                                                          
│ ├── AddStudentServlet.java                                                                                                                                       
│ ├── AddRoomServlet.java                                                                                                                                          
│ ├── AllocateRoomServlet.java                                                                                                                                     
│ ├── PaymentServlet.java                                                                                                                                          
│ ├── ComplaintServlet.java                                                                                                                                        
│ ├── DownloadReceiptServlet.java                                                                                                                                  
│ ├── DBConnection.java                                                                                                                                          
│ └── ...                                                                                                                                          
│                                                                                                                                          
├── src/main/webapp/                                                                                                                                          
│ ├── dashboard.jsp                                                                                                                                          
│ ├── index.jsp                                                                                                                                          
│ ├── navbar.jsp                                                                                                                                          
│ ├── addStudent.jsp                                                                                                                                          
│ ├── addRoom.jsp                                                                                                                                          
│ ├── payment.jsp                                                                                                                                          
│ ├── paymentDetails.jsp                                                                                                                                          
│ ├── complaint.jsp                                                                                                                                          
│ ├── viewStudents.jsp                                                                                                                                          
│ ├── viewRooms.jsp                                                                                                                                          
│ ├── viewAllocations.jsp                                                                                                                                          
│ ├── viewComplaints.jsp                                                                                                                                           
│ ├── style.css                                                                                                                                                
│ └── WEB-INF/                                                                                                                                                

---

## 🚀 Features

### 👨‍🎓 Student Module
- Add new students
- View student details
- Search students

### 🛏 Room Module
- Add rooms
- View room availability
- Edit/Delete rooms

### 🔄 Allocation Module
- Allocate room to students
- View active allocations
- Vacate rooms

### 💰 Payment Module
- Add fee payment
- Track due amount
- View payment details
- Download txt receipt

### ⚠ Complaint Module
- Add complaints
- View complaints
- Update complaint status

---

## ⚙️ Setup Instructions

1. Install:
   - Java JDK 17+
   - Apache Tomcat 11
   - Oracle XE

2. Import project into Eclipse

3. Add required JAR files:
   - `ojdbc.jar`
     
4. Configure database in:
DBConnection.java


5. Run project on Tomcat:
http://localhost:8081/Hostel1/


---

## ❗ Common Issues

### 🔴 ORA-00001 Error
Duplicate primary key → Use unique Student ID

### 🔴 404 Error
Check:
- Servlet URL mapping
- File name spelling

### 🔴 PDF Not Downloading
Ensure:
```java
response.setContentType("application/pdf");
🔮 Future Scope
Login Authentication
Admin Dashboard Analytics
Online Payment Integration
Email Notifications
Mobile App Version
👨‍💻 Author
Akhilesh Kombe
📄 License
This project is created for academic purposes.
