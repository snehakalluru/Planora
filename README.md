##Planora is a full-stack student productivity and study-planning platform built with Django. It brings academic tasks, deadlines, daily schedules, habits, study resources, and AI-assisted exam planning into one workspace.

**Live application:** [https://planora-wh9j.onrender.com](https://planora-wh9j.onrender.com/)

## Problem Statement

Students commonly manage assignments, revision plans, deadlines, study sessions, habits, and notes across several disconnected tools. This fragmented workflow makes it difficult to:

- See all upcoming academic responsibilities in one place
- Identify overdue or high-priority work
- Turn a large exam syllabus into a realistic study plan
- Build a consistent daily study routine
- Receive timely reminders before deadlines
- Keep personal study data separate and private

The problem becomes more serious when several subjects and deadlines overlap. A missed assignment or poorly planned revision period can create stress, late submissions, and inefficient use of study time.

## Why Planora Was Built

Planora was created to provide students with one organized, accessible study workspace. Instead of only recording tasks, the application helps users:

- Understand their current workload
- Prioritize what should be completed next
- Convert exam topics into structured revision plans
- Connect study resources to a specific subject
- Follow a daily timetable
- Maintain productive habits
- Track progress over time

The goal is not just to store information, but to help students make better planning decisions and remain consistent.

## Solution Overview

Planora combines several productivity tools into a single authenticated application:

- **Task management:** Create, edit, delete, filter, and complete academic tasks.
- **Priority planning:** Categorize work as High, Medium, or Low priority.
- **Deadline awareness:** Identify due-today, upcoming, overdue, and late-completed tasks.
- **Progress dashboard:** View task totals, completion progress, priority summaries, and recent completion activity.
- **Calendar view:** Review tasks grouped by calendar dates.
- **Daily timetable:** Schedule and complete time-based study activities.
- **Habit tracker:** Record recurring habits and monitor consistency.
- **Exam planner:** Enter a subject, topics, and difficulty level to generate an exam-oriented study plan.
- **PDF support:** Upload study material and use extracted text as context for the exam planner.
- **Planner history:** Save, review, and delete generated plans.
- **Reminders:** Send email notifications for upcoming task deadlines.
- **Private workspaces:** Use Django authentication so each user can access only their own data.

## Why It Is Useful

Planora reduces manual planning effort and improves academic organization.

| Need | How Planora Helps |
| --- | --- |
| Workload visibility | Dashboard summaries show pending, completed, overdue, and due-soon tasks |
| Better prioritization | Priority filters and task summaries help users focus on important work |
| Exam preparation | AI-generated plans provide topic priorities, explanations, questions, revision notes, and study schedules |
| Deadline control | Reminder settings and deadline alerts help prevent last-minute submissions |
| Consistent study habits | Timetable and habit features support routine building |
| Centralized resources | Uploaded PDFs can support exam planning and remain associated with the account |
| Personal organization | Authentication ensures that tasks and planning history remain separate between users |

## Who Benefits

### School and College Students

Students can manage assignments, projects, revision schedules, exam preparation, and daily study activities from one place.

### Students Preparing for Exams

Users can convert a subject and topic list into a structured plan that includes important topics, explanations, exam-level questions, revision guidance, and a day-by-day schedule.

### Students Building Better Habits

Habit and timetable features help users establish regular study routines and track consistency.

### Educators and Mentors

Educators can recommend Planora as a simple organization and planning tool for students who need help managing academic responsibilities.

### Individual and Small-Group Study Users

Anyone managing learning goals can use the task, calendar, timetable, resource, and reminder features to organize their study workload.

## Architecture

Planora is a server-rendered Django web application organized into separate apps for users, tasks, and habits.

```text
Browser
  |
  | HTTP / HTTPS
  v
Django URLs and Views
  |
  +-- users app       Authentication, registration, login, logout
  +-- tasks app       Tasks, dashboard, calendar, timetable, reminders,
  |                    PDF resources, exam planner, planner history
  +-- habits app      Habit creation and progress tracking
  |
  v
Django ORM
  |
  v
SQLite in local development or PostgreSQL when DATABASE_URL is configured
```

### Application Structure

| Component | Responsibility |
| --- | --- |
| `studyflow/` | Django project settings, root URLs, WSGI configuration, and Celery settings |
| `users/` | Registration and login/logout integration |
| `tasks/` | Task management, dashboard, timetable, calendar, reminders, PDF resources, and exam planner |
| `habits/` | Habit tracking functionality |
| `templates/` | Server-rendered Bootstrap-based pages |
| `static/` | Global and feature-specific CSS and JavaScript |
| `media/` | Uploaded study resources |

### Exam Planner Architecture

```text
Student input
  Subject + Topics + Difficulty
  Optional uploaded PDF
        |
        v
Django ExamPlannerForm
        |
        v
PDF text extraction with PyPDF2
        |
        v
Structured prompt construction
        |
        v
OpenRouter API
  OpenAI GPT-4o-mini
        |
        v
Generated exam plan
  Important topics
  Clear explanations
  Exam questions
  Study plan
  Revision notes
        |
        v
PlannerRequest saved for the authenticated user
```

The planner stores only the user's subject, topics, difficulty level, and generated response. Uploaded study resources are stored separately.

### Data Model

The main models include:

- `Task`: User-owned task, deadline, reminder time, priority, status, and completion time.
- `PlannerRequest`: Generated exam plan and its input details.
- `StudyResource`: PDF or other study file uploaded by a user.
- `DailyTimetableTask`: User-owned scheduled study activity.
- `Habit` and habit-related models: Habit data and tracking information.

### External Integrations

- **OpenRouter:** Generates AI-assisted exam plans.
- **Gmail SMTP or another SMTP provider:** Sends task reminder emails.
- **Render:** Hosts the production application.
- **WhiteNoise:** Serves static files in production.
- **Gunicorn:** Runs the Django application in production.
- **Celery and Redis:** Support scheduled reminder tasks when configured.

## Technology Stack

- Python
- Django 5
- SQLite or PostgreSQL
- Django Authentication
- Bootstrap
- HTML, CSS, and JavaScript
- PyPDF2
- OpenRouter API
- Celery and Redis
- Gunicorn
- WhiteNoise
- Render

## Local Setup

### Prerequisites

- Python 3.10 or newer
- pip
- Optional: Redis for asynchronous task scheduling
- Optional: an OpenRouter API key for the exam planner
- Optional: SMTP credentials for reminder emails

### Installation

```powershell
git clone https://github.com/snehakalluru/Planora.git
cd Planora
python -m pip install -r requirements.txt
cd studyflow
python manage.py migrate
python manage.py runserver
```

Open `http://127.0.0.1:8000/`.

### Environment Variables

Create `studyflow/.env` or configure the variables in the deployment environment.

```env
DJANGO_SECRET_KEY=replace-with-a-secure-secret-key
DJANGO_DEBUG=True
DJANGO_ALLOWED_HOSTS=127.0.0.1,localhost

OPENROUTER_API_KEY=your_openrouter_api_key

EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USE_TLS=True
EMAIL_HOST_USER=your_email_address
EMAIL_HOST_PASSWORD=your_email_app_password
DEFAULT_FROM_EMAIL=your_email_address

DATABASE_URL=optional_postgresql_database_url
CELERY_BROKER_URL=redis://127.0.0.1:6379/0
CELERY_RESULT_BACKEND=redis://127.0.0.1:6379/0
```

Without `OPENROUTER_API_KEY`, the application can still run, but exam-plan generation will return an API configuration error.

## Running Tests

From the project root:

```powershell
cd Planora\studyflow
python manage.py test
```

The test suite covers task ownership, dashboard behavior, reminders, planner requests, PDF uploads, API error handling, and other core workflows.

## Deployment

The repository includes `render.yaml` and `build.sh` for Render deployment.

The build process:

1. Installs dependencies.
2. Collects static files.
3. Runs Django migrations.

The web service runs Gunicorn from the `studyflow` project directory.

## Security and Privacy

- Authentication protects task and planner views.
- Task and timetable objects are queried with the signed-in user's identity.
- Django CSRF and authentication middleware protect state-changing operations.
- Production security settings support HTTPS redirects, secure cookies, HSTS, and content type protection.
- API keys and email credentials should be provided as environment variables, not committed to source control.

## Project Documentation

Additional project documents are available in the repository:

- [Quick Start Guide](QUICK_START_GUIDE.md)
- [Exam Planner Implementation](EXAM_PLANNER_IMPLEMENTATION.md)
- [Technical Architecture](TECHNICAL_ARCHITECTURE.md)
- [Project Completion Summary](PROJECT_COMPLETION_SUMMARY.md)
