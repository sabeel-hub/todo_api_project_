# Django To-Do API Project

This is a **Django REST Framework API project** for managing a simple To-Do list.  
It is a **backend-only project** — no frontend is included. You can interact with the API using tools like **Postman** or **curl**.

---

## Features

- Add, update, delete, and view To-Do tasks.
- Mark tasks as completed.
- API endpoints return **JSON responses**.
- Built with **Django 5** and **Django REST Framework**.

---

## Project Structure

todo_api_project/
├── todo_project/ # Main Django project folder
├── todo/ # Django app for To-Do tasks
├── db.sqlite3 # SQLite database
├── manage.py # Django management script
├── requirements.txt # Python dependencies
├── README.md # Project documentation

yaml
Copy code

---

## Installation

1. Clone the repository:

```bash
git clone https://github.com/sabeel-hub/todo_api_project_.git
cd todo_api_project
Create a virtual environment (optional but recommended):

bash
Copy code
python -m venv venv
venv\Scripts\activate      # Windows
source venv/bin/activate   # macOS/Linux
Install dependencies:

bash
Copy code
pip install -r requirements.txt
Apply migrations:

bash
Copy code
python manage.py migrate
Load example To-Do data (optional):

bash
Copy code
python manage.py loaddata todos.json
Run the development server:

bash
Copy code
python manage.py runserver
API Endpoints
API Root:

nginx
Copy code
GET http://127.0.0.1:8000/api/
To-Do List:

bash
Copy code
GET    /api/todos/       # List all tasks
POST   /api/todos/       # Create a new task
PUT    /api/todos/<id>/  # Update a task
DELETE /api/todos/<id>/  # Delete a task
Replace <id> with the ID of the task.

Usage
You can test the API using Postman, curl, or the DRF browsable API. Example with curl:

bash
Copy code
curl -X GET http://127.0.0.1:8000/api/todos/
Notes
No superuser or frontend is needed for this project.

The project uses SQLite as the default database.

Author
Sabeel
College Coursework Submission
GitHub: https://github.com/sabeel-hub/todo_api_project_.git

yaml
Copy code

---

## **2. requirements.txt**

```text
Django==5.2.7
djangorestframework==4.3.1
This ensures anyone can install the exact versions you used.

3. Example To-Do data (todos.json)
json
Copy code
[
    {
        "model": "todo.todo",
        "pk": 1,
        "fields": {
            "title": "Maths exam preparation",
            "completed": false
        }
    },
    {
        "model": "todo.todo",
        "pk": 2,
        "fields": {
            "title": "Complete Django project",
            "completed": true
        }
    }
]
Save this as todos.json in your project root.

Load it with:

bash
Copy code
python manage.py loaddata todos.json



✅ Quick start for your
Clone the repo

Create & activate virtualenv

pip install -r requirements.txt

python manage.py migrate

python manage.py loaddata todos.json (optional)

python manage.py runserver

Visit /api/ or /api/todos/

