# Quick Note Application

A Flask-based web application that enables users to securely create, view, update, and delete personal notes. The application stores notes in an SQLite database and provides user authentication to ensure that each user can access only their own notes.

## Features

### Authentication

* User registration
* Secure user login
* User logout
* Password hashing
* Session management

### Notes Management

* Create new notes
* View saved notes
* Update existing notes
* Delete notes
* Notes linked to individual user accounts

### Security

* CSRF protection
* Input validation and sanitization
* SQL injection prevention using SQLAlchemy
* Secure session handling
* Account lockout after multiple failed login attempts
* Rate limiting on sensitive endpoints
* Secure cookie configuration

## Tech Stack

* **Backend:** Flask (Python)
* **Database:** SQLite
* **ORM:** SQLAlchemy
* **Frontend:** HTML, CSS, Jinja2
* **Authentication:** Flask-Login
* **Forms:** Flask-WTF
* **Password Hashing:** Passlib
* **Rate Limiting:** Flask-Limiter

## Project Structure

```text
Quick-Note-Application/
│
├── ca2/
│   ├── __init__.py
│   ├── auth.py
│   ├── models.py
│   ├── views.py
│   └── templates/
│       ├── base.html
│       ├── home.html
│       ├── login.html
│       └── sign_up.html
│
├── main.py
├── requirements.txt
└── README.md
```

## Installation

Clone the repository:

```bash
git clone https://github.com/Shivendra-20/Quick-Note-Application.git
```

Move into the project directory:

```bash
cd Quick-Note-Application
```

Create a virtual environment:

### Windows

```bash
python -m venv venv
venv\Scripts\activate
```

### Linux/macOS

```bash
python3 -m venv venv
source venv/bin/activate
```

Install the required packages:

```bash
pip install -r requirements.txt
```

Run the application:

```bash
python main.py
```

Open your browser and visit:

```
http://127.0.0.1:5000
```

## Configuration

The application uses SQLite as the default database. Configuration values such as the secret key, session timeout, and database URI can be modified in the application's configuration file.

Example configuration:

```python
SECRET_KEY
SQLALCHEMY_DATABASE_URI
SQLALCHEMY_TRACK_MODIFICATIONS
SESSION_COOKIE_SECURE
SESSION_COOKIE_HTTPONLY
SESSION_COOKIE_SAMESITE
PERMANENT_SESSION_LIFETIME
```

## Requirements

* Python 3.x
* Flask
* Flask-Login
* Flask-WTF
* Flask-Limiter
* SQLAlchemy
* Passlib
* Werkzeug
* Jinja2

Install all dependencies with:

```bash
pip install -r requirements.txt
```

## Future Improvements

* Search notes
* Rich text editor
* Note categories
* Dark mode
* File attachments
* REST API
* Responsive mobile interface

## License

This project is intended for educational purposes. If your implementation includes code from third-party open-source projects, follow the terms of their respective licenses and retain any required attribution and license notices.
