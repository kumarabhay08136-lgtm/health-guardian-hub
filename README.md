# Health Guardian Hub

Health Guardian Hub is a healthcare website that I created to make basic health-related information and services easier to access in one place.

The main idea of this project is to provide users with useful features like doctors, hospitals, medicines, diseases, appointments, BMI calculation and ambulance information.

## Features

* User registration and login
* Doctor information
* Hospital information
* Medicine information
* Disease information
* Appointment booking
* BMI calculator
* Ambulance service
* Admin panel
* MongoDB database
* Responsive design

## Technologies Used

### Frontend

* React
* TypeScript
* Vite
* Tailwind CSS
* React Router

### Backend

* Python
* FastAPI
* Uvicorn
* MongoDB
* Motor
* JWT Authentication

## Project Structure

The project has two main parts:

```text id="4m8xhz"
health-guardian-hub/
│
├── health-guardian-hub-main/
│   └── Frontend
│
└── health-guardian-backend/
    └── Backend
```

## How to Run the Project

### Frontend

First go to the frontend folder:

```bash id="c4j5ra"
cd health-guardian-hub-main
```

Install the required packages:

```bash id="1q1s2w"
npm install
```

Start the frontend:

```bash id="l1ndxk"
npm run dev
```

The frontend will normally run on:

```text id="x4w7zv"
http://localhost:5173
```

## Backend

Open another terminal and go to the backend folder:

```bash id="e5g4nq"
cd health-guardian-backend
```

Install Python packages:

```bash id="m2j9ra"
pip install -r requirements.txt
```

Start the backend:

```bash id="6d5y8c"
uvicorn main:app --reload
```

The backend will normally run on:

```text id="v6k3xq"
http://127.0.0.1:8000
```

API documentation can be opened at:

```text id="p8n2ws"
http://127.0.0.1:8000/docs
```

## Database

This project uses MongoDB for storing application data.

The MongoDB connection details are stored in the `.env` file.

Example:

```env id="8k3p7m"
MONGODB_URL=your_mongodb_url
DATABASE_NAME=health_guardian_hub
SECRET_KEY=your_secret_key
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=1440
```

The `.env` file should not be uploaded to GitHub because it contains private information.

## Build Frontend

To create the production build:

```bash id="n4h7x2"
npm run build
```

This will create a `dist` folder.

## Purpose of the Project

I made this project to learn and practice full-stack web development using React, Python, FastAPI and MongoDB.

It also helped me understand how frontend and backend applications communicate with each other and how data can be stored and managed using a database.

## Future Improvements

In the future, I would like to add more features such as:

* Online doctor consultation
* Better appointment management
* More health-related tools
* Improved admin dashboard
* Better mobile experience
* More security features

## Author

Health Guardian Hub

Made as a full-stack healthcare web project.
