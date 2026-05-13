# Schedulo

Schedulo is a professional timetable scheduling platform built with Flask. It generates weekly academic schedules by enforcing strict hard constraints for room, teacher, and student allocation while optimizing soft preferences for efficient, practical timetable layouts.

## Project Overview

This project provides a web interface for managing:
- Teachers
- Courses (theory and lab)
- Rooms (lecture and lab)
- Student groups
- Time slots
- Course offerings
- Lab course policies

The main value of the project is its timetable generation engine, which schedules course offerings into rooms and timeslots by solving a constrained assignment problem.

## Key Features

- CRUD management for teachers, courses, rooms, student groups, time slots, course offerings, and lab policies
- Demo data loader for quick setup and testing
- Timetable generation based on a custom scheduling algorithm
- Schedule view with filtering by group, teacher, or course
- PDF export of generated timetables using WeasyPrint
- Uses SQLite as a lightweight local database

## Algorithm Focus

The core of this project relies on a custom scheduling algorithm implemented in `master_algoritham.py`.

The algorithm enforces hard constraints, including:
- A teacher cannot teach two offerings in the same timeslot
- A room cannot host two offerings in the same timeslot
- A student group cannot attend two offerings in the same timeslot
- Every course offering must be scheduled for its required number of sessions
- Lecture courses must use lecture rooms
- Lab courses must use lab rooms and occupy contiguous time blocks on the same day
- Lab course policies can restrict lab assignments to a specific faculty building

It also uses a cost-based selection and restart strategy to improve schedule quality and soft preferences like room capacity fit, teacher load balance, elective placement, and consecutive student scheduling.

## Technologies Used

- Python
- Flask
- Flask-SQLAlchemy
- SQLite
- WeasyPrint
- HTML/CSS/Jinja2 templates

## Project Structure

- `app.py` — Flask application factory and entry point
- `config.py` — application configuration and SQLite setup
- `models.py` — SQLAlchemy database models for all entities
- `routes.py` — web routes, CRUD views, timetable generation, PDF export
- `master_algoritham.py` — scheduling engine and timetable generation logic
- `demo_data.py` — demo database seeding helper
- `weekly_pdf_builder.py` — PDF timetable layout support
- `templates/` — HTML templates for the web UI
- `static/` — CSS and JavaScript assets

## Getting Started

1. Install Python 3.10+ or compatible Python version.
2. Install required libraries:
   ```bash
   pip install flask flask_sqlalchemy weasyprint
   ```
3. Run the application:
   ```bash
   python app.py
   ```
4. Open your browser at `http://127.0.0.1:5000`

## Notes

- The timetable generator is the main engine of the project, and the app is designed around its ability to handle hard constraints first.
- The current algorithm is focused on hard constraint satisfaction and soft cost optimization; it will save the best feasible schedule found within runtime limits.
- If required data or resources are missing, the generator returns informative error messages and may save a partial timetable.

## License

This project does not contain a formal license file. Add one if you want to make your usage terms explicit.
