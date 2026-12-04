# CloudLearn – Cloud-Based E-Learning and Course Management Platform

## Project Overview

CloudLearn is a cloud-based e-learning and course management platform developed using Node.js, Express.js and MySQL. It provides a centralized environment where students can access courses, watch video lessons, submit assignments and attempt quizzes, while instructors can manage courses and evaluate student submissions.

The platform includes role-based access for Students, Instructors and Administrators, with features designed to support an interactive and organized online learning experience.

## Key Features

### Student Module
- User registration and secure login.
- Browse and enroll in available courses.
- Access course lessons and learning materials.
- Resume video lessons from the last saved playback position.
- Submit lab assignments using text, links or file uploads.
- Attempt quizzes and receive server-side evaluation.
- Track enrolled courses and continue learning.

### Instructor Module
- Create and manage courses.
- Add lessons and learning materials.
- View student assignment submissions.
- Evaluate and grade student work.

### Admin Module
- Manage platform users.
- Activate or deactivate user accounts.
- View platform statistics.

## Technologies Used

| Category | Technologies |
|---|---|
| Backend | Node.js, Express.js |
| Frontend | HTML, CSS, JavaScript |
| Database | MySQL |
| Authentication | Token-based authentication |
| Cloud Platform | Microsoft Azure |
| DevOps | Jenkins |
| Web Server | Nginx |
| Process Management | PM2 |
| Storage | Azure Blob Storage |
| Version Control | Git, GitHub |

## System Architecture

The application follows a client-server architecture.

```text
       Student / Instructor / Admin
                   |
                   v
             Web Interface
          HTML, CSS, JavaScript
                   |
                   v
             Express REST API
                   |
                   v
              MySQL Database
                   |
                   v
        Course, User and Progress Data
```

The frontend communicates with the backend through REST API endpoints. The Express server processes requests, applies business logic and interacts with the MySQL database.

## Important Functionalities

### Video Progress Tracking
- Saves video playback progress automatically.
- Updates progress every 10 seconds, on pause and when leaving the page.
- Stores playback information in the database.
- Resumes lessons from the previously saved position.

### Assignment Management
- Students can submit assignments using text, links or file uploads.
- Uploaded files are stored in the application.
- Instructors can review and grade submissions.

### Quiz Management
- Quiz answers are validated on the server.
- Correct answers are not exposed to the frontend before submission.

### Role-Based Access
The platform supports three user roles:
- Student
- Instructor
- Administrator

Each role has access to its respective functionalities.

## Cloud and DevOps Architecture

The project includes an Azure deployment architecture designed to separate application and database services.

**Microsoft Azure**
- Virtual Machines for application and database hosting.
- Virtual Network with separate application and database subnets.
- Network Security Groups for access control.
- Azure Blob Storage for video storage.
- Azure Monitor for infrastructure monitoring.

**Jenkins CI/CD**
- Jenkins pipeline for automated deployment.
- GitHub integration and webhook-based triggering.
- Deployment to application servers.

**Application Deployment**
- Nginx as a reverse proxy.
- Node.js application managed using PM2.
- MySQL hosted separately on a database virtual machine.

## Project Structure

```text
cloudlearn/
│
├── server.js
├── schema.sql
├── seed.js
├── Jenkinsfile
├── .env.example
├── .gitignore
├── package.json
│
└── public/
    ├── index.html
    ├── css/
    │   └── style.css
    ├── js/
    │   ├── core.js
    │   ├── auth.js
    │   ├── student.js
    │   ├── lesson.js
    │   ├── instructor.js
    │   ├── admin.js
    │   └── main.js
    ├── videos/
    │   └── sample.mp4
    └── uploads/
```

## Installation and Setup

### Prerequisites
- Node.js 18 or later
- MySQL 8
- npm

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd cloudlearn
```

### 2. Configure the Database

Create the database and tables using:

```bash
mysql -u root -p < schema.sql
```

### 3. Configure Environment Variables

Copy `.env.example` to `.env` and configure:

```env
PORT=3000
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=cloudlearn_app_db
JWT_SECRET=your_secret_key
```

Use your actual database credentials.

### 4. Install Dependencies

```bash
npm install
```

### 5. Seed Demo Data

```bash
npm run seed
```

Demo account password: `demo123`

Demo accounts:
- Student: student@demo.com
- Instructor: instructor@demo.com
- Admin: admin@demo.com

### 6. Start the Application

```bash
npm start
```

Open the application at:

http://localhost:3000

Health check:

http://localhost:3000/api/health

## API Overview

| Method | Endpoint | Purpose |
|---|---|---|
| POST | /api/register | User registration |
| POST | /api/login | User login |
| GET | /api/courses | Retrieve courses |
| GET | /api/courses/:id | Retrieve course details |
| POST | /api/courses/:id/enroll | Enroll in a course |
| GET / PUT | /api/lessons/:id/progress | Retrieve or update video progress |
| POST | /api/labs/:id/submissions | Submit assignments |
| GET | /api/instructor/submissions | View submissions |
| PUT | /api/submissions/:id/grade | Grade submissions |
| POST | /api/quizzes/:id/attempt | Submit quiz answers |
| GET | /api/admin/stats | View platform statistics |

## Security and Configuration

- Environment variables for sensitive configuration.
- Token-based authentication.
- Role-based access control.
- Server-side quiz answer validation.
- Database access restrictions in the Azure architecture.
- File upload restrictions and size limits.

## Project Contributions

**Siddhi Naik – Application Development**
- Frontend development.
- Backend REST API implementation.
- Authentication and role-based functionality.
- Course, lesson, assignment and quiz management.

**Shrila Naik Tari – Database, Cloud and DevOps**
- MySQL database configuration.
- Azure infrastructure and deployment.
- Jenkins CI/CD pipeline.
- Server configuration and monitoring.


## Screenshots

### Sign In
![Sign In](Screenshots/SignIn.png)

### Log In
![Log In](Screenshots/LogIn.png)

### Dashboard
![Dashboard](Screenshots/Dashboard.png)

### Course Page
![Course Page](Screenshots/CoursePage.png)

### Code Editor
![Code Editor](Screenshots/Code%20Editor.png)

### Quiz
![Quiz](Screenshots/Quiz.png)

### Course
![Course](Screenshots/Course.png)

### Instructor Dashboard
![Instructor](Screenshots/Instructor.png)

### Admin Dashboard
![Admin](Screenshots/Admin.png)


## Project Objective

The objective of CloudLearn is to develop a scalable and accessible online learning platform that simplifies course management, improves student learning experiences and provides instructors and administrators with effective management tools.


