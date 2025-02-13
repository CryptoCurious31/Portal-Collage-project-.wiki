The College Portal is a web-based platform designed to facilitate seamless interaction between teachers and students by providing features like assignment management, announcements, notifications, and authentication.

The system is built using ASP.NET Core Web API for the backend and MySQL for data storage. It supports JWT-based authentication, ensuring secure access for both students and teachers.

/CollegePortal
│── /Backend (ASP.NET Core Web API)
│   ├── Controllers
│   ├── Models
│   ├── Services
│   ├── Repositories
│   ├── Data (Database Migrations)
│   ├── Middleware (JWT Authentication)
│── /Frontend (React.js or Razor Pages)
│   ├── Components
│   ├── Pages
│   ├── Styles
│── /Database (MySQL)
│   ├── college_portal_schema.sql
│── README.md
│── .gitignore


Progress So Far

Initial Setup
Installed .NET SDK & MySQL (via XAMPP)
Set up ASP.NET Core Web API as the backend
Configured MySQL Database

Database Schema (MySQL)
We have created the following tables:

Users (Teachers & Students)
Assignments
Submissions
Announcements
Notifications

. User Authentication (JWT Token)
Implemented JWT authentication for secure login and registration
Added role-based access control (Teacher vs. Student)
1) API Development
2) Authentication API (Register/Login)
3) Teacher APIs

Create/Edit/Delete Assignments
Post Announcements
View Student Submissions
Student APIs

. View Assignments
. Submit Assignments
. Read Announcements
. Receive Notifications

Site Map & Flowchart (Current Step)
We have generated a Mermaid.js flowchart for the site structure
Working on front-end implementation for dashboards

.) Next Steps
1) Implement Frontend UI (Razor Pages or React.js)
2) Integrate API with Frontend
3) Optimize the User Experience (UX)
