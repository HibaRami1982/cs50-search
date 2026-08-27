# CS50 Wiki

A Django-based encyclopedia web application inspired by Wikipedia.

## About

CS50 Wiki is a web application developed as part of Harvard University's CS50 Web Programming with Python and JavaScript course.

The application allows users to browse encyclopedia entries, search for articles, create new entries, edit existing entries, and navigate between related pages.

## Features

- Browse encyclopedia entries
- Search for entries
- View individual articles
- Create new entries using Markdown
- Edit existing entries
- Random page navigation
- Markdown rendering
- Responsive user interface

## Technologies

- Python
- Django
- HTML
- CSS
- JavaScript
- Markdown
- SQLite

## Project Structure

```text
cs50-wiki/
│
├── encyclopedia/
│   ├── migrations/
│   ├── static/
│   ├── templates/
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── urls.py
│   └── views.py
│
├── entries/
│
├── wiki/
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
├── manage.py
└── .gitignore
````

## Installation

Clone the repository:

```bash
git clone https://github.com/HibaRami1982/cs50-wiki.git
```

Navigate to the project directory:

```bash
cd cs50-wiki
```

Install the required dependencies:

```bash
pip install django markdown2
```

Apply the migrations:

```bash
python manage.py migrate
```

Start the development server:

```bash
python manage.py runserver
```

Open the application in your browser at:

```text
http://127.0.0.1:8000/
```

## How It Works

### Browse Entries

Users can browse available encyclopedia entries from the main page.

### Search

Users can search for encyclopedia entries. The application supports searching for both exact and partial matches.

### Create Entries

Users can create new encyclopedia entries using Markdown content.

### Edit Entries

Existing entries can be edited and updated using Markdown.

### Random Page

Users can navigate to a randomly selected encyclopedia entry.

### Markdown Rendering

Markdown content is converted into HTML for a formatted and readable article experience.

## Learning Objectives

This project demonstrates practical experience with:

* Django models and views
* URL routing
* Django templates
* Template inheritance
* Forms and validation
* CRUD functionality
* Markdown processing
* Search functionality
* Static files
* Database operations
* Building a complete web application

## Course

This project was completed as part of:

**CS50's Web Programming with Python and JavaScript**

by Harvard University.

## Author

**Hiba Rami**

GitHub: [https://github.com/HibaRami1982](https://github.com/HibaRami1982)
ولا تنفذي أوامر `git clone` أو `pip install` الموجودة داخل README في الـTerminal؛ هي تعليمات للمستخدم الذي يريد تشغيل المشروع.
```
