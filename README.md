Task Management Application

Project Overview

This project is a full-stack Task Management Application developed as part of the Thiranex Internship – Task 2.

The application helps users create, update, manage, and track their daily tasks through a responsive web interface.

Key Features

- User Registration
- Secure User Login and Logout
- User Authentication and Authorization
- Create New Tasks
- View Existing Tasks
- Update Task Details
- Update Task Status
- Delete Tasks
- Due Date Management
- User-specific Task Management
- Responsive Design for Desktop and Mobile

Technologies Used

Frontend:

- HTML5
- CSS3
- JavaScript

Backend:

- Python
- Flask

Database:

- SQLite

Authentication:

- Password Hashing
- Session Management

Tools:

- Google Colab
- GitHub

Project Structure

Task_Management_Application/
├── app.py
├── requirements.txt
├── Procfile
├── README.md
├── templates/
│   ├── index.html
│   ├── auth.html
│   └── dashboard.html
└── static/
    ├── style.css
    └── script.js

Installation and Execution

1. Install the required dependencies:

pip install -r requirements.txt

2. Run the application:

python app.py

3. Open the browser:

http://127.0.0.1:5000

4. Register a new account and log in to manage tasks.

CRUD Operations

- Create – Add new tasks.
- Read – View existing tasks.
- Update – Modify task details and status.
- Delete – Remove tasks.

API Endpoints

- GET "/api/tasks" – View tasks.
- POST "/api/tasks" – Create a task.
- PUT "/api/tasks/<id>" – Update a task.
- DELETE "/api/tasks/<id>" – Delete a task.

Expected Outcome

A functional task management application with user authentication, database integration, API handling, and task tracking features.

Conclusion

This project provides practical experience in full-stack application development, backend API integration, database management, authentication, and CRUD operations.

Author

[Student Name]

Thiranex Internship
Task 2 – Task Management Application
