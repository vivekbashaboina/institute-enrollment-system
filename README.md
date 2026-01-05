# Institute Enrollment Management System

## Overview

The **Institute Enrollment Management System** is a full-stack web application built using **Django** and **Django REST Framework**.
It allows students to register, view available courses, and enroll, while administrators can manage courses and monitor enrollments through an admin dashboard.

This project demonstrates backend development skills, REST API design, database management, authentication, and clean project structure following Django best practices.


## Features

### User Features

* User registration and authentication
* View available courses
* Enroll in courses
* Secure session handling

### Admin Features

* Admin dashboard using Django Admin
* Create, update, and delete courses
* View enrolled students
* Manage users and enrollments

### Technical Features

* RESTful APIs for course data
* Role-based access (Admin vs Student)
* Modular Django apps (`courses`, `users`)
* Secure data storage
* SQLite database for local development

---

## Tech Stack

### Backend

* Python 3
* Django
* Django REST Framework

### Database

* SQLite (development)
* Easily extendable to MySQL or PostgreSQL

### Frontend

* HTML5
* CSS3
* Django Templates

### Tools & Libraries

* Django ORM
* Django Admin
* Virtual Environment (venv)
* Git & GitHub

---

## Project Structure

```
Course-Registration-System-main/
│
├── courses/                 # Course and enrollment logic
│   ├── models.py
│   ├── views.py
│   ├── serializers.py
│   ├── urls.py
│   └── admin.py
│
├── users/                   # User management
│   ├── models.py
│   ├── views.py
│   └── urls.py
│
├── reg/                     # Project configuration
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
│
├── manage.py
├── README.md
└── venv/
```

---

## REST API Endpoints

| Method | Endpoint        | Description                 |
| ------ | --------------- | --------------------------- |
| GET    | `/api/courses/` | Fetch all available courses |

Example Response:

```json
{
  "count": 3,
  "courses": [
    {
      "id": 1,
      "course_name": "Python Programming",
      "course_code": "PY101",
      "credits": 3
    }
  ]
}
```

---

## Setup Instructions

### Prerequisites

* Python 3.10+
* pip
* Virtual environment support

---

### Local Setup

1. Clone the repository

```bash
git clone <your-github-repo-link>
cd Course-Registration-System-main
```

2. Create and activate virtual environment

```bash
python -m venv venv
venv\Scripts\Activate
```

3. Install dependencies

```bash
pip install django
pip install djangorestframework
```

4. Configure database
   The project uses **SQLite** by default (no extra setup required).

5. Run migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

6. Create admin user

```bash
python manage.py createsuperuser
```

7. Run the server

```bash
python manage.py runserver
```

---

## Access Application

* Application:
  `http://127.0.0.1:8000/`

* Admin Dashboard:
  `http://127.0.0.1:8000/admin/`

---

## Key Learnings

* Designing scalable Django project structures
* Implementing REST APIs using Django REST Framework
* Handling authentication and authorization
* Database schema design using Django ORM
* Debugging environment and dependency issues
* Building interview-ready backend applications

---

## Future Enhancements

* Token-based authentication (JWT)
* Pagination and filtering for APIs
* Frontend enhancement using React
* Deployment on AWS (EC2 + RDS)
* Email notifications for enrollment

---

## Author

**Vivek Bashaboina**
Software Developer

---

## License

This project is for educational and interview demonstration purposes.

---

## NEXT STEPS (IMPORTANT)

Now that README is done, I strongly recommend:

1. **Commit this README**

```bash
git add README.md
git commit -m "Updated detailed project README"
git push
```

2. Next, I can help you with:

*  Final API polish
*  Dummy data for demo
*  **Exact 7–8 minute video script (word-by-word)**
* Final submission ZIP for Daxwell


