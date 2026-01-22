## Lab: Building and Testing a REST API with Postman

### Learning Objectives

By the end of this lab, you will be able to:

* Create a REST API using **Node.js and Express**
* Implement **CRUD endpoints** (GET, POST, PUT, DELETE)
* Use **Postman** to test API routes
* Understand HTTP methods, status codes, and JSON responses

---

## Prerequisites

Students should have:

* Node.js installed
* Basic JavaScript knowledge
* Familiarity with npm
* Postman installed (or web version)

---

## Tech Stack

* Node.js
* Express.js
* Postman

---

## Lab Scenario

You are building a simple **Task Manager API** that allows clients to manage tasks using RESTful endpoints.

Each task will have:

```json
{
  "id": number,
  "title": string,
  "completed": boolean
}
```

Data will be stored **in memory** (no database).

---

## Lab Instructions

---

### Part 1: Project Setup

1. Create a new project folder:

```bash
mkdir task-api
cd task-api
npm init -y
```

2. Install Express:

```bash
npm install express
```

3. Create a file named `server.js`

4. Add basic server setup:

```js
const express = require('express');
const app = express();

app.use(express.json());

const PORT = 3000;

app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
```

5. Start the server:

```bash
node server.js
```

---

### Part 2: Create API Endpoints

Add the following in-memory data structure:

```js
let tasks = [
  { id: 1, title: 'Learn Express', completed: false },
  { id: 2, title: 'Test API with Postman', completed: false }
];
```

---

#### GET All Tasks

```js
app.get('/tasks', (req, res) => {
  res.json(tasks);
});
```

---

#### GET Task by ID

```js
app.get('/tasks/:id', (req, res) => {
  const task = tasks.find(t => t.id === parseInt(req.params.id));
  if (!task) {
    return res.status(404).json({ message: 'Task not found' });
  }
  res.json(task);
});
```

---

#### POST Create a Task

```js
app.post('/tasks', (req, res) => {
  const newTask = {
    id: tasks.length + 1,
    title: req.body.title,
    completed: false
  };
  tasks.push(newTask);
  res.status(201).json(newTask);
});
```

---

#### PUT Update a Task

```js
app.put('/tasks/:id', (req, res) => {
  const task = tasks.find(t => t.id === parseInt(req.params.id));
  if (!task) {
    return res.status(404).json({ message: 'Task not found' });
  }
  task.title = req.body.title ?? task.title;
  task.completed = req.body.completed ?? task.completed;
  res.json(task);
});
```

---

#### DELETE a Task

```js
app.delete('/tasks/:id', (req, res) => {
  const index = tasks.findIndex(t => t.id === parseInt(req.params.id));
  if (index === -1) {
    return res.status(404).json({ message: 'Task not found' });
  }
  tasks.splice(index, 1);
  res.status(204).send();
});
```

---

### Part 3: Testing with Postman

Using Postman:

#### Test GET all tasks

* Method: `GET`
* URL: `http://localhost:3000/tasks`

#### Test GET by ID

* Method: `GET`
* URL: `http://localhost:3000/tasks/1`

#### Test POST

* Method: `POST`
* URL: `http://localhost:3000/tasks`
* Body → Raw → JSON:

```json
{
  "title": "Build REST API"
}
```

#### Test PUT

* Method: `PUT`
* URL: `http://localhost:3000/tasks/1`
* Body:

```json
{
  "completed": true
}
```

#### Test DELETE

* Method: `DELETE`
* URL: `http://localhost:3000/tasks/2`

---

### Part 4: Reflection & Wrap-Up

Students should answer:

1. Which HTTP method is used for creating resources?
2. Why do we use status codes like `201` and `404`?
3. What happens to the data when the server restarts?
4. How would this API change if a database were added?

---

## Lab Deliverables

Students should submit:

* `server.js`
* Screenshot(s) of successful Postman requests
* Written answers to reflection questions
