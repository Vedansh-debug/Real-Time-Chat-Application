# Real-Time Chat Application 💬

A real-time group chat application built using **React.js, Node.js, Express.js, and Socket.IO**. It allows multiple users to join a common chat room, exchange messages instantly, and see when other users are typing.

The application uses **Socket.IO for real-time, bidirectional communication** between the client and server, eliminating the need to refresh the page to receive new messages.

## 🚀 Features

- **Real-Time Messaging:** Send and receive messages instantly.
- **Group Chat:** Multiple users can join a common chat room.
- **Typing Indicator:** See when another user is typing.
- **User Identification:** Join the chat using a username.
- **Message Timestamps:** Display the time when each message is sent.
- **Auto-Scroll:** Automatically scroll to the latest message.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| React.js | Frontend library for building the user interface |
| Node.js | JavaScript runtime environment for the backend |
| Express.js | Backend web framework for handling HTTP requests |
| Socket.IO | Real-time, bidirectional communication between client and server |
| Tailwind CSS | Styling and responsive UI design |

## ⚙️ How It Works

1. Users enter a username to join the chat room.
2. The frontend establishes a connection with the backend using Socket.IO.
3. When a user sends a message, the frontend emits a `chatMessage` event.
4. The backend receives the event and broadcasts the message to other users in the same room.
5. Socket.IO also handles typing indicators and room notifications.

## 📚 What I Learned

While building this project, I gained practical experience with:

- Client-server communication.
- WebSocket-based communication using Socket.IO.
- React Hooks such as `useState`, `useEffect`, and `useRef`.
- Creating a backend server using Node.js and Express.js.
- Handling real-time events and managing chat rooms.

## 🔮 Future Improvements

- User authentication.
- Private chat rooms.
- Message storage using MongoDB.
- Online/offline user status.
- Message delivery and read receipts.

---

**Built as a learning project to understand real-time web application development.**
