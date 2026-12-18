1. TaskMate-Student-Task-Management-System
TaskMate is a student task management application designed to help students organize and manage their academic activities efficiently. It allows users to create, update, track, and delete tasks through a simple and user-friendly interface.
TaskMate – Student Task Management System

2. Features and Functionality

- Add new tasks.
- View the list of tasks.
- Delete tasks.
- Mark tasks as completed.
- Manage task descriptions and details.
- Store task information using MongoDB.
- Simple and user-friendly interface.

3. Technologies Used

Frontend:

- React.js
- HTML
- CSS
- JavaScript
- Vite

Backend:

- Node.js
- Express.js

Database:

- MongoDB Atlas
- Mongoose

Development Tools:

- Visual Studio Code
- Git
- GitHub

4. Application Architecture

TaskMate follows a three-tier architecture.

1. Presentation Layer: React.js provides the user interface.
2. Application Layer: Node.js and Express.js handle application logic and API requests.
3. Database Layer: MongoDB stores task-related information.

Architecture:

        Student/User
             |
             v
       React Frontend
             |
             v
       Express.js API
             |
             v
        Node.js Server
             |
             v
         MongoDB

5. Setup and Installation

Prerequisites

- Node.js and npm
- MongoDB Atlas account
- Visual Studio Code
- Git

Clone the Repository

git clone YOUR_GITHUB_REPOSITORY_URL

Backend Setup

cd backend
npm install

Create a ".env" file inside the backend folder:

PORT=5000
MONGO_URI=your_mongodb_connection_string

Start the backend:

npm run dev

Frontend Setup

Open another terminal:

cd frontend/taskmate-ui
npm install
npm run dev

Open the local URL displayed in the terminal.

6. Running the Application

1. Start the MongoDB connection.
2. Run the backend server.
3. Start the React frontend.
4. Open the application in your browser.
5. Use the interface to manage student tasks.

7. Screenshots and Demonstration

Add screenshots of:

- TaskMate home page.
- Add-task interface.
- Task list.
- Completed-task interface.

Demo Video: Add your demonstration video link here.

8. AI Development Experience – Code0

During development, AI assistance was used to support the development process, understand technical concepts, troubleshoot errors, and improve the project structure.

Specific AI-Assisted Development Tasks

1. Project structure planning and frontend/backend organization.
2. Generating and understanding React component code.
3. Developing Express.js backend and REST API logic.
4. Configuring MongoDB Atlas and troubleshooting database connection errors.
5. Debugging frontend development environment and dependency issues.

Update this section to accurately identify Code0 and describe how you personally used it.

9. Future Enhancements

- User authentication and registration.
- Task search and filtering.
- Calendar-based task management.
- Reminder notifications.
- Dashboard with task statistics.

10. Author

Developed as a student project.

Project Name: TaskMate – Student Task Management System
