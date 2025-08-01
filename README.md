# VehicleParkingApp-MAD-1-2025-May-
A Flask-based Vehicle Parking Management System with user and admin modules, real-time booking, live slot tracking, and booking analytics using SQLite.

## 📌 Project Overview
This is a **web-based Vehicle Parking Management System** designed using **Flask (Python)** for backend logic and **SQLite** as the database. The application facilitates **vehicle slot booking for users** and **slot/lot management for admins**, complete with data visualizations and summary dashboards.

This project was developed as part of the **Modern Application Development - I** course under the **IIT Madras Diploma in Programming** program.


## 🧠 Core Features

### 👤 User Panel
- **User Registration & Login**
  - Session-based secure login with basic validation.
- **User Dashboard**
  - View recent 5 bookings, search for available slots with real-time results.
- **Slot Booking**
  - Select available slots and book based on location, capacity, and availability.
  - Prevents duplicate bookings using vehicle number checks.
- **Booking Summary**
  - Displays full history: vehicle number, slot, entry/exit time, cost.
  - Includes bar charts (via Matplotlib) for usage analysis.
- **Edit Profile**
  - Update email and password securely.
- **Release Slot**
  - Calculates parking fee based on duration and updates availability.

### 👨‍💼 Admin Panel
- **Admin Authentication**
  - Separate login route for admin access.
- **Slot Management**
  - Add, update, or delete parking slots and define pricing and capacity.
- **Lot Management**
  - Assign slots, track occupancy, and view real-time availability.
- **Registered User View**
  - Full list of registered users and associated details.
- **Admin Dashboard**
  - Detailed view of all slots and lots under management.
- **Analytics Dashboard**
  - Visual data:
    - Slot-wise lot capacity (Pie)
    - Earnings per slot (Pie)
    - Slot availability (Bar)

--

## 🛠️ Tech Stack

| Layer / Role            | Technology             |
|-------------------------|------------------------|
| Backend Framework       | Flask (Python)         |
| Database                | SQLite3                |
| Template Rendering      | Jinja2                 |
| Frontend                | HTML, Bootstrap        |
| Visualization           | Matplotlib             |
| Data Handling           | Python `datetime`, `io`, `base64` |

--
## Project structure
```
## vehicle-parking-system/
|-- app.py
|-- parkingvehicle.db
|-- templates/
|   |-- about.html
|   |-- admin_adit_slot.html
|   |-- admin_dashboard.html
|   |-- admin_login.html
|   |-- admin_slot.html
|   |-- admin_summary.html
|   |-- already_booked.html
|   |-- contact.html
|   |-- edit_profile.html
|   |-- login.html
|   |-- lot_view.html
|   |-- register.html
|   |-- search.html
|   |-- summary.html
|   |-- user_booking.html
|   |-- user_dashboard.html
|   |-- view_registered_user.html
|   |-- welcome.html

```
## 🚀 How to Run the Project

### 🧰 Prerequisites
- Python 3.8 or above installed
- Basic understanding of Flask and SQLite
- The following Python packages must be installed:
  ```bash
  pip install flask matplotlib

---
##🗂️ Folder Setup
---
Ensure your project folder contains the following:
--
|-- app.py — Main Flask application file  
|-- parkingvehicle.db — SQLite database  
|-- templates/ — Jinja2 HTML files  

---
## 🚀 Running the Project

### ✅ Step-by-Step Guide

1. **Open Terminal or Command Prompt**  
   Navigate to your project folder:
   ```bash
   cd path/to/vehicle-parking-system
2. **Start the Flask application:**

  ```bash
  python app.py

3. **Access the application:**

 ``` text
  http://localhost:5000
```
🛠 After Setup

```
**🧍 For Users:**

Register as a new user

Test the booking system
**👨‍💼 For Admins:
**
---
Log in to manage parking slots
View system analytics
---
**📊 Data Visualization:
**
Visit /summary for user statistics
Visit /admin_summary for admin charts
---
**🙏 Acknowledgements**---
IIT Madras faculty and course instructors of Modern Application Development
Open-source documentation of Flask, SQLite, and Matplotlib
Stack Overflow and Python communities for debugging help and reference logic

