# MERN Chat Application

A real-time chat application built using the MERN stack with Socket.IO for instant messaging.

## Features

- User Registration & Login
- Real-time Messaging
- Avatar Selection
- Responsive UI
- MongoDB Database
- Socket.IO Communication

## Tech Stack

### Frontend
- React.js
- Axios
- Styled Components
- React Router
- Socket.IO Client

### Backend
- Node.js
- Express.js
- MongoDB
- Mongoose
- Socket.IO
- bcrypt

## Project Structure

```
.
├── client/ (or public/)
├── server/
├── docker-compose.yml
└── README.md
```

## Installation

### Clone Repository

```bash
git clone https://github.com/yourusername/mern-chat-app.git
cd mern-chat-app
```

### Backend

```bash
cd server
npm install
```

Create a `.env` file.

Example:

```
PORT=5000
MONGO_URL=your_mongodb_connection_string
```

Run the backend:

```bash
npm start
```

### Frontend

```bash
cd client
npm install
npm start
```

The application will run at:

```
http://localhost:3000
```

## Environment Variables

Backend:

```
PORT=
MONGO_URL=
```

Frontend:

```
REACT_APP_HOST=http://localhost:5000
```

## Screenshots

Add screenshots inside an `images/` folder.

- Login Page
- Registration Page
- Chat Screen

## Future Improvements

- Group Chat
- Online Status
- Typing Indicator
- Message Read Receipts
- File Sharing
- Voice & Video Calls

