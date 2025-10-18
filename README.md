# ChatHub

This is a simple WebSocket-based chat application that allows real-time communication between multiple clients. The project consists of a backend WebSocket server and a frontend user interface.

## Features
- Real-time messaging between clients.
- Differentiation between your messages and others' messages.
- Automatic reconnection logic for seamless communication.
- Simple and clean user interface.

## Project Structure
```
chat-websocket/
├── backend/
│   ├── server.js       # WebSocket server implementation
│   └── package.json    # Node.js dependencies
├── frontend/
│   ├── index.html      # Chat interface
├── README.md           # Project documentation
```

## Prerequisites
- Node.js installed on your system.

## Setup Instructions

### Backend
1. Navigate to the `backend` directory:
   ```bash
   cd backend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the WebSocket server:
   ```bash
   node server.js
   ```
   The server will run on `ws://localhost:8080`.

### Frontend
1. Open the `frontend/index.html` file in your browser.
2. Start chatting!

## How It Works
1. **Backend**:
   - The WebSocket server listens for client connections.
   - Messages sent by one client are broadcasted to all connected clients.
2. **Frontend**:
   - The user interface allows users to send and receive messages in real-time.
   - Messages are styled to differentiate between your messages and others' messages.

## Future Enhancements
- Add user authentication.
- Persist chat history using a database.
- Improve the UI with modern frameworks like React or Vue.

## License
This project is open-source and available under the [MIT License](LICENSE).