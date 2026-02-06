# Task Manager API
This project is a REST API for managing tasks, built using Symfony, API Platform, and Docker.

The API allows users to create tasks, update tasks, and mark tasks as completed.

##  Technologies Used

- Symfony Framework
- API Platform
- Doctrine ORM
- MySQL
- Docker & Docker Compose

## Project Information

- **Project Folder Name:** task-manager-api  
- **Database Name:** task_manager_api  
- **API Base Path:** /api  

### Available Endpoints

- **GET /api/tasks**  
  Retrieves all tasks.

- **POST /api/tasks**  
  Creates a new task.

- **PUT /api/tasks/{id}**  
  Updates an existing task.

- **PATCH /api/tasks/{id}**  
  Partially updates a task and is used to mark a task as completed.

- **DELETE /api/tasks/{id}**  
  Deletes a task.
  
### Installation Steps

```bash
cd task-manager-api
composer install
docker-compose up -d
php bin/console doctrine:migrations:migrate
symfony server:start

Database
Name: task_manager_api
Port: 3307
PHPMyAdmin: http://localhost:8080
User: jjpalalon3 / Pass: jjpalalon@090304

### Example: Create a Task (POST)

```json
{
  "title": "Finish Activity 1",
  "description": "Task Manager API demo",
  "isCompleted": false
}

