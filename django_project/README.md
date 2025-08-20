🚀 Laboratorio 1 - Django Adventures Squad
A modern Django web application with a clean, organized structure developed for D.A.Empresariales - Semana 1.
📋 Overview
This project follows a custom structure:

src/: Main code directory

config/: Project configuration
core/: Main application

venv/: Virtual environment (not tracked in git)

📅 Fecha de entrega: 20 de Agosto, 2025
⏰ Desarrollo completado: 14:49 hrs
👥 Team Members
RolIntegranteResponsabilidad🎖️ Team LeaderLuis GalvanProject setup & Windows configuration🎨 Frontend DeveloperIntegrante 2CSS styling & UI/UX design🔧 Backend DeveloperIntegrante 3Django models & views logic🧪 QA TesterIntegrante 4Testing & quality assurance
✨ Features

📱 Clean and organized Django 5.2.5 structure
🛠️ Separation of settings and application code
📦 Ready to use with frontend frameworks
🔒 Admin interface for content management
🎨 Modern CSS styling with responsive design
✨ Interactive UI elements and animations
📊 Item management system with CRUD operations

🏗️ Project Structure
django_project/
│
├── venv/ # Virtual environment
├── src/ # Main code directory
│ ├── manage.py # Django management script
│ ├── requirements.txt # Project dependencies
│ │
│ ├── config/ # Project configuration
│ │ ├── settings.py # Main settings
│ │ ├── urls.py # URL routing
│ │ └── wsgi.py # WSGI configuration
│ │
│ └── core/ # Main application
│ ├── models.py # Data models
│ ├── views.py # View logic
│ ├── admin.py # Admin configuration
│ ├── urls.py # App URLs
│ ├── migrations/ # Database migrations
│ ├── templates/ # HTML templates
│ │ ├── base.html
│ │ └── core/item_list.html
│ └── static/ # Static files
│ └── core/css/styles.css
│
└── README.md # This file
🔧 Installation

Clone this repository
Create and activate a virtual environment:
cmdpython -m venv venv
venv\\Scripts\\activate

Install dependencies:
cmdcd src
pip install -r requirements.txt

Apply migrations:
cmdpython manage.py migrate

Create a superuser:
cmdpython manage.py createsuperuser

🚀 Running the Project
cmdcd src
python manage.py runserver
Access the site at http://127.0.0.1:8000/ and admin at http://127.0.0.1:8000/admin/
🎯 Completed Challenges
✅ Challenge 1: CSS Styling

Added modern CSS styling with CSS variables
Implemented responsive design for mobile devices
Created smooth animations and hover effects
Added Font Awesome icons for better UX

✅ Challenge 2: Interactivity

Enhanced UI with interactive elements
Added floating action buttons
Implemented smooth transitions
Created user-friendly empty states

🔄 Challenge 3: API + Frontend (In Progress)

Django REST Framework endpoints
Frontend integration with vanilla JS/React
Full CRUD operations via API

🛠️ Development

Add models to core/models.py
Create views in core/views.py
Add URL patterns in core/urls.py
Create templates in core/templates/
Add styling in core/static/core/css/

🔧 Key Technologies

Django 5.2.5 - Web framework
Python 3.x - Programming language
SQLite - Database (development)
HTML5/CSS3 - Frontend markup and styling
Font Awesome - Icon library
Responsive Design - Mobile-first approach

📚 Learning Outcomes

✅ Django project structure and organization
✅ Model-View-Template (MVT) pattern
✅ Django Admin interface customization
✅ Static files management
✅ Database migrations
✅ Responsive web design principles
✅ CSS animations and transitions

📝 License
This project is licensed under the MIT License - see the LICENSE file for details.
👤 Authors
Django Adventures Squad

Luis Galvan (Team Leader)
Integrante 2 (Frontend Developer)
Integrante 3 (Backend Developer)
Integrante 4 (QA Tester)

Universidad: D.A.Empresariales
Curso: Desarrollo de Aplicaciones Empresariales
Ciclo: 4to Ciclo

Built with ❤️ using Django 5.2.5 | August 2
