# WebOps Django Application

A full-stack, monolithic web application built using the Python **Django** framework. This project follows Django's Model-View-Template (MVT) architecture to serve dynamic web pages alongside a robust user authentication and management system.

## 📁 Project Architecture

```text
├── webops/           # Core project configuration (Settings, URLs, WSGI)
├── users/            # Dedicated application handling user management
│   ├── templates/    # Server-side HTML templates for frontend views
│   ├── static/       # App-specific CSS, JS, and asset files
│   ├── forms.py      # User input handling and validation rules
│   ├── models.py     # Database schemas for user profiles/data
│   └── views.py      # Core backend logic processing requests
├── db.sqlite3        # Local development database
└── manage.py         # Django administration CLI script
