# Project Title:
**ThesisHub: Automated Thesis Supervision Allocation & Management System**

## Team Members:
- **Abdullah Nazmus-Sakib** (ID: 383)  
- **Khaled Mahmud Jon** (ID: 391)  
- **Shah Sultan** (ID: 379)  
- **Tawhidul Islam** (ID: 395)

## Project Overview

**ThesisHub** is an intelligent, web-based system developed to streamline and automate the process of thesis supervision allocation and management in academic institutions. It addresses the inefficiencies of manual allocation by intelligently matching students with supervisors based on predefined criteria such as research interests, availability, and workload balance.

The system is designed to reduce administrative burden, minimize mismatches, and enhance transparency, communication, and overall efficiency throughout the thesis lifecycle — from supervisor assignment to project completion.



# 📘 ThesisHub – Project Flow Documentation

## 📖 Overview
**ThesisHub** is a web-based system to automate the **thesis supervision allocation process** in the CSE department.  
It digitizes group formation, teacher preference selection, supervisor allocation, task assignment, and evaluation.

---

## 🏠 Project Flow Screens & Navigation

### 1. Landing Screen
- Project Title: **ThesisHub**
- Buttons: `Login`, `Register`

**Flow:**
- New users → `Register`
- Returning users → `Login`

---

### 2. Authentication Screens
- **Login Screen**
  - Inputs: User ID, Password
  - Redirects to dashboard based on role

- **Register Screen**
  - Inputs: Name, ID, Email, Password
  - Role: (Student / Teacher – requires Chairman approval)

---

### 3. Student Flow

#### Student Dashboard
- Menu Options:
  - `Group Management`
  - `Teacher Preferences`
  - `My Supervisor`
  - `Tasks`
  - `Notifications`

#### Student Screens
1. **Group Management** – create/join group
2. **Preference Submission** – rank teachers
3. **My Supervisor** – view assigned teacher
4. **Tasks** – submit deliverables, track progress
5. **Notifications** – alerts about assignments

---

### 4. Teacher Flow

#### Teacher Dashboard
- Menu Options:
  - `My Groups`
  - `Assign Tasks`
  - `Evaluate Tasks`
  - `Final Marks`
  - `Notifications`

#### Teacher Screens
1. **My Groups** – view assigned groups
2. **Assign Tasks** – create/edit tasks
3. **Evaluate Tasks** – review student work
4. **Final Marks** – mark out of 100
5. **Notifications** – submission alerts

---

### 5. Chairman Flow (Admin)

#### Chairman Dashboard
- Menu Options:
  - `View Groups`
  - `Sort Groups`
  - `Supervisor Allocation`
  - `Override Assignments`
  - `Reports`
  - `Notifications`

#### Chairman Screens
1. **View Groups** – group details with CGPA
2. **Sort Groups** – auto-sort by CGPA
3. **Supervisor Allocation** – assign teachers (max 2 groups per teacher)
4. **Override Assignments** – manual reassignment
5. **Reports** – generate PDF/CSV reports
6. **Notifications** – pending approvals, updates

---

### 6. Common Screens
- **Profile Screen** – edit details
- **Notifications** – alerts & updates
- **Logout** – return to landing screen

---

# 📊 Screen Navigation Flow

## 🏠 Homepage
![Homepage Screen](/Resourch/images/telegram-cloud-photo-size-5-6134355442617402877-y.jpg "Homepage")




# **4. User Interface**

The system will have three main user roles — **Student, Teacher, Chairman (Admin)**. Each role will have its own dashboard and interface design.

---

## **4.1 Student UI**

### **Login/Registration Page**

- **Inputs**: Student ID, Password.
- **Action**: Redirects to Student Dashboard upon successful login.
- **Visuals**: Modern, minimal form with highlighted borders on focus.
- **Sounds**: Soft notification sound on successful login.

### **Dashboard (Student)**

- **Modules**: Group Formation, Teacher Preference Submission, Assigned Supervisor, Task Progress, Evaluation Report.
- **Navigation**: Top navigation bar with _Home, Tasks, Notifications, Logout_.

#### **Group Formation Page**

- Students can form a group of two members.
- **Visuals**: Dropdown/auto-search box for selecting a group partner.

#### **Teacher Preference Submission Page**

- List of teachers displayed in preference order.
- **Visuals**: Drag-and-drop ordering or priority numbering system.

#### **Task Progress Page**

- Displays supervisor-assigned tasks with deadlines.
- **Visuals**: Progress bar for each task’s completion status.

#### **Evaluation Page**

- Displays marks and feedback for each submission.
- **Visuals**: Tabular format for clarity.

---
