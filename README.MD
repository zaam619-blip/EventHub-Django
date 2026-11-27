# EventHub — Django Event Management System

EventHub is a complete web application built with **Django** for managing events, categories, and attendee registrations.

## Developer
- **Developed by:** Samiira Mahamed Adaani

## Features
- **Full CRUD Operations:** Create, read, update, and delete events.
- **Category & Search Filtering:** Filter events by category or search by title, location, and organizer.
- **Booking & Validation:** Register participants for specific events with duplicate-booking prevention and success/error notifications.
- **Responsive UI:** Built with HTML5, CSS3, and Bootstrap.

## How to Run Locally
1. Clone the repository:
   ```bash
   git clone https://github.com
   cd EventHub-Django
   ```
2. Activate virtual environment:
   ```bash
   venv\Scripts\activate
   ```
3. Run migrations and start server:
   ```bash
   python manage.py migrate
   python manage.py runserver
   ```
