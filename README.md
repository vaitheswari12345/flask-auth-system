Flask Login and Registration System
📖 Project Overview

This project is a Flask-based web application designed to perform user authentication through a login and registration system. It allows users to register their details, log in using valid credentials, maintain sessions after authentication, and securely log out. User information is stored and managed using an SQLite database.

The project demonstrates backend web development concepts such as routing, database integration, session handling, and form validation using Flask.

✨ Key Features

User Registration with SQLite Database

Login Authentication Using Stored Credentials

Session Management for Logged-in Users

Logout Functionality

Flash Messages for Success and Error Alerts

Responsive UI Using Bootstrap

🛠️ Technologies Used

Backend: Python, Flask

Database: SQLite

Frontend: HTML, CSS, Bootstrap

Tools: VS Code, GitHub

🗂️ Project Structure
flask-login-system/
│
├── app.py
├── register.db
├── templates/
│   └── loginandregister/
│       ├── index3.html        # Login Page
│       ├── Register.html      # Registration Page
│       └── customer.html      # User Dashboard
└── README.md

⚙️ Application Workflow

A new user registers using the registration form.

User details are stored in the SQLite database.

The user logs in using registered credentials.

On successful authentication, a session is created.

The user is redirected to the customer dashboard.

Logout clears the session and redirects to the login page.
