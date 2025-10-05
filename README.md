# Student Management System
NodeJS + Express + MongoDB + Mongoose  
======================

This is a NodeJS and Express-based Student Management System that performs CRUD (Create, Read, Update, Delete) operations using MongoDB and Mongoose.  
It demonstrates backend API development with a clean MVC structure and schema validation.

---

## What does this application do?
-------------------------------
This application allows you to manage student records.  
You can:
- Create a new student  
- View all students or a single student by ID  
- Update student information  
- Delete a student from the database  

The server listens on the defined port, default: `3000`.

---

## Tech Stack
- **Node.js** – Backend runtime environment  
- **Express.js** – Web application framework  
- **MongoDB** – Database for storing student data  
- **Mongoose** – ODM for MongoDB  

---

## Project Structure

project-folder/
│
├── app.js # Main server file
├── config/
│ └── database.js # MongoDB connection
├── controllers/
│ └── studentController.js # Controller logic for CRUD
├── models/
│ └── Student.js # Mongoose schema and model
├── routes/
│ └── studentRoutes.js # API routes for students
├── index.html # Basic HTML test page
└── package.json # Dependencies and scripts

yaml
Copy code

---

## How to run?
You can run the application in one of the following ways:

1. **Press `F5`** – Starts the application in debug mode.  
2. **Or via terminal:**  
   ```bash
   npm install
   node app.js
This will start the application on port 3000.

MongoDB Setup
Make sure MongoDB is running locally or add a connection string in a .env file:

bash
Copy code
MONGODB_URI=mongodb://localhost:27017/studentDB
API Endpoints
Method	Endpoint	Description
GET	/students	Get all students
GET	/students/:id	Get a specific student by ID
POST	/students	Create a new student
PUT	/students/:id	Update a student
DELETE	/students/:id	Delete a student

Example POST Body
json
Copy code
{
  "name": "John Doe",
  "age": 21,
  "course": "Computer Science"
}
Example Response
json
Copy code
{
  "_id": "652d1a93b7e1a3b2d6b1a01f",
  "name": "John Doe",
  "age": 21,
  "course": "Computer Science",
  "createdAt": "2025-10-05T10:30:00.000Z",
  "updatedAt": "2025-10-05T10:30:00.000Z"
}
How to test?
Via curl command:
Open a terminal.

Run:

bash
Copy code
curl http://localhost:3000/students
Press 'Enter' to make the request.

Via Thunder Client or Postman:
Open Thunder Client or Postman.

Create a new request.

Enter the URL (e.g., http://localhost:3000/students) and select HTTP method (GET, POST, PUT, DELETE).

For POST/PUT, include a JSON body and click Send.

Error Handling
The API sends clear error messages for missing or invalid data.

Example:

json
Copy code
{
  "message": "Name is required"
}
Author
Chirayu Arora
GitHub: @chirayuarora

License
This project is open-source and available under the MIT License.