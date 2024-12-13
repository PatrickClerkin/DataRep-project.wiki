Project Overview
This is a todo list web application built using a MERN stack. This application allows users too:
Add, update, delete and mark todos as completed.
Schedule todos with due dates.
View completed todos on a separate page.
Add and view comments for each todo.

1. Application Stack (MERN Stack)
Frontend: Built with React.js for a dynamic and responsive UI.
Backend: Developed using Node.js and Express.js for server-side logic and routing.
Database: Uses MongoDB Atlas for secure, cloud-based data storage.
Mongoose: Integrated for schema-based interaction with MongoDB.

2. Client-Side Setup
Frontend initialized using Create React App.
Multiple React components used.

3. Client-Side Routing
Implemented with react-router-dom for navigation between:
Todos Page: Add, view, and manage todos.
Completed Todos Page: View completed tasks.
Schedule Page: Calendar-like view of todos with due dates.

4. API Endpoints and Communication
Axios used for client-server communication.
API Endpoints:
GET /api/todos - Fetch all todos.
POST /api/todos - Add a new todo.
PUT /api/todos/:id - Update or mark a todo as completed.
DELETE /api/todos/:id - Delete a todo.
Backend connects to MongoDB via Mongoose.

5. Data Handling
CRUD Operations:
Create: Add todos and comments using POST.
Read: Retrieve todos/comments using GET.
Update: Mark todos as completed using PUT.
Delete: Remove todos/comments using DELETE.

6. Organized Project Structure
Client-Side:
Components in /components.
Services in /services.
Routing managed in App.js.

-Server-Side:
Routes in /routes.
Models in /models.
Main server logic in index.js.