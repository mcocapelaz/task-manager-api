# Task Manager API

A simple REST API built with **Node.js** and **Express** to manage tasks. It supports full CRUD operations and uses in-memory storage, so no database setup is required.

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) v18 or higher
- npm

### Installation

1. Clone the repository:
```
git clone https://github.com/mcocapelaz/task-manager-api.git
cd task-manager-api
```
2. Install dependencies:

```
npm install
```

3. Start the server:

```
npm start
```

4. The server will run at http://localhost:3000.

## Tech Stack

Runtime: Node.js

Framework: Express v5

Storage: In-memory (no database required)

## API Endpoints

Base URL: http://localhost:3000/api

## Method	Endpoint	Description

| Method | Endpoint   | Description         |
| ------ | ---------- | ------------------- |
| GET    | /tasks     | Get all tasks       |
| GET    | /tasks/:id | Get a task by ID    |
| POST   | /tasks     | Create a new task   |
| PUT    | /tasks/:id | Update a task by ID |
| DELETE | /tasks/:id | Delete a task by ID |

## Usage Examples

Get all tasks
```
GET /api/tasks
```
Response:
```
json
{
  "status": "success",
  "data": [
    { "id": "1", "title": "Learn Node.js", "completed": false },
    { "id": "2", "title": "Build a REST API", "completed": true }
  ]
}
```
Create a task

```
POST /api/tasks
Content-Type: application/json

{
  "title": "My new task",
  "completed": false
}
```
Response:
```
json
{
  "status": "success",
  "data": {
    "id": "4",
    "title": "My new task",
    "completed": false
  }
}
```
Update a task
```
PUT /api/tasks/1
Content-Type: application/json

{
  "completed": true
}
```
Delete a task
```
DELETE /api/tasks/1
```
Response:

json
```
{
  "status": "success",
  "message": "Task deleted successfully"
}
```
## Error Handling
All errors return a JSON response with the following format:
```
json
{
  "status": "error",
  "message": "Task not found"
}
```
## Status Code	Meaning
400	Bad Request (missing fields)
404	Task not found

## License
This project is licensed under the MIT License.
