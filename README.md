# Modern To-Do App

A full-stack To-Do application with a modern blue theme, built with React, Node.js, Express, and MongoDB.

## Features

- Create, read, update, and delete to-do items
- Mark tasks as complete
- Responsive design that works on all devices
- Beautiful modern blue UI
- Loading states and error handling
- Form validation

## Tech Stack

### Frontend
- React 18 with Vite
- Axios for API calls
- CSS with modern styling

### Backend
- Node.js with Express
- MongoDB with Mongoose
- REST API
- CORS enabled

## Setup Instructions

### Prerequisites

- Node.js (v18+) installed
- MongoDB running locally or remote MongoDB instance

### Installation

1. Clone the repository or create two separate folders for frontend and backend.

2. **Backend Setup:**

   bash
   cd backend
   npm install
   

3. **Frontend Setup:**

   bash
   cd frontend
   npm install
   

4. **Environment Configuration:**

   - Backend: Copy `.env.example` to `.env` and update `MONGO_URI`.
   - Frontend: No additional configuration needed (uses default API URL).

5. **Run the Application:**

   - Start MongoDB service if using local MongoDB.
   - In backend folder:
     bash
     npm run dev
     
   - In another terminal, in frontend folder:
     bash
     npm run dev
     

   The frontend will be available at `http://localhost:5173` and backend at `http://localhost:5000`.

## API Endpoints

- `GET /api/todos` - Get all todos
- `GET /api/todos/:id` - Get single todo
- `POST /api/todos` - Create new todo
- `PUT /api/todos/:id` - Update todo
- `DELETE /api/todos/:id` - Delete todo

## Project Structure



├── backend/
│   ├── server.js          # Main server file
│   ├── package.json       # Backend dependencies
│   └── .env.example       # Environment variables example
├── frontend/
│   ├── public/index.html  # HTML template
│   ├── src/
│   │   ├── App.jsx        # Main React component
│   │   ├── main.jsx       # React entry point
│   │   └── App.css        # Styles
│   ├── package.json       # Frontend dependencies
│   └── vite.config.js     # Vite configuration (not shown)
└── README.md             # This file


## Development Notes

- The frontend uses React functional components with hooks.
- All API calls use Axios with proper error handling.
- The UI includes loading states and error messages.
- The design is fully responsive and works on mobile devices.
- Form validation is implemented both frontend (basic) and backend (express-validator).

## License

This project is for educational purposes. Feel free to use and modify as needed.