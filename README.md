# Ashewa-Task
Ashewa Task Manager API

* API Endpoints:
- POST /api/register/ — Register new users
- POST /api/login/ — Login, returns token
- GET, POST /api/tasks/ — List and create tasks (filter by status and due date)
- PUT, DELETE /api/tasks/{id}/ — Update or delete tasks (only own tasks)
- GET /api/admin/users/ — Admin-only list of users
- POST /api/admin/import/ — Admin import trigger to import data to secondary DB