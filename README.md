# Django CRUD Web Application

## Overview

This project is a web-based application developed using Django that implements full CRUD (Create, Read, Update, Delete) operations. It demonstrates the use of Django’s built-in features for backend development, database interaction, and dynamic content rendering.

The application allows users to manage records efficiently through a structured interface, ensuring proper data handling and validation.

---

## Problem Statement

Managing structured data manually or through unorganized systems often leads to data inconsistency, redundancy, and difficulty in updates. Many small-scale systems lack an efficient way to:

* Store and organize records systematically
* Update or modify existing data without errors
* Remove outdated or incorrect entries
* Maintain data integrity and validation

This project addresses these issues by providing a centralized web-based system where users can perform all data operations in a controlled and efficient manner.

---

## Features

* Create new records using user-friendly forms
* Retrieve and display all records in a structured format
* Update existing records with proper validation
* Delete records securely
* Organized project structure following Django standards
* Backend logic implemented using Django views
* Database interaction handled through Django ORM

---

## Technology Stack

* Backend: Python, Django
* Frontend: HTML, CSS (Django Templates)
* Database: SQLite
* Tools: Git, GitHub, VS Code

---

## Project Structure

project_folder/

│
├── app_name/
│   ├── migrations/
│   ├── templates/
│   ├── static/
│   ├── models.py
│   ├── views.py
│   ├── forms.py
│   ├── urls.py

│
├── project_folder/
│   ├── settings.py
│   ├── urls.py

│
├── db.sqlite3
├── manage.py
└── README.md

---

## Installation and Setup

1. Clone the repository
   git clone https://github.com/your-username/django-crud-app.git
   cd django-crud-app

2. Create a virtual environment
   python -m venv venv

3. Activate the virtual environment

Windows:
venv\Scripts\activate

Mac/Linux:
source venv/bin/activate

4. Install dependencies
   pip install django

5. Apply migrations
   python manage.py migrate

6. Run the development server
   python manage.py runserver

7. Open in browser
   http://127.0.0.1:8000/

---

## Functionality

* Create: Add new data entries
* Read: View stored records
* Update: Modify existing records
* Delete: Remove unwanted records

---

## Learning Outcomes

* Understanding Django architecture (MVT pattern)
* Working with Django ORM for database operations
* Implementing CRUD operations in a web application
* Handling forms and user input validation
* Structuring a scalable Django project

---

## Future Enhancements

* User authentication and authorization
* Integration with PostgreSQL or MySQL
* Improved user interface using modern frontend frameworks
* Deployment on cloud platforms

---

## Author

Dipanshu Gupta
