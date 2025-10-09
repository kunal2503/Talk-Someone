
🧩 Overview

TalkSomeone is a modern real-time chat web app where users can:
🗨️ Create an account and log in securely
💬 Send and receive messages instantly
🧍‍♂️ See online/offline user status
⚡ Chat one-on-one in real time
🔒 Enjoy secure communication powered by JWT authentication

🚀 Features

✅ User authentication (login/register)
✅ Real-time messaging with Socket.io
✅ Online/offline user status tracking
✅ Clean, modern UI (React + Tailwind CSS)
✅ MongoDB for storing users and chat messages
✅ RESTful API built with Express.js

🛠️ Tech Stack
Layer	Technology
Frontend	React.js, Tailwind CSS
Backend	Node.js, Express.js
Database	MongoDB
Realtime	Socket.io
Auth	JWT + bcrypt.js
📂 Folder Structure

TalkSomeone/
│
├── backend/
│ ├── controllers/ → Logic for users & chat
│ ├── models/ → MongoDB schemas
│ ├── routes/ → Express API routes
│ ├── server.js → Main backend entry
│ └── config/ → DB & environment setup
│
├── frontend/
│ ├── src/
│ │ ├── components/ → UI Components
│ │ ├── pages/ → Login, Register, Chat
│ │ ├── App.js → React entry point
│ │ └── index.js
│ └── package.json
│
├── .env → Environment variables
├── .gitignore
├── package.json
└── README.md

⚙️ Installation & Setup
🔹 1. Clone the repository

git clone https://github.com/your-username/talksomeone.git

cd talksomeone

🔹 2. Setup backend

cd backend
npm install
npm start

🔹 3. Setup frontend

cd ../frontend
npm install
npm run dev

🔹 4. Environment variables

Create a .env file inside /backend and add the following:

PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret

🧠 How It Works

1️⃣ When a user logs in, a JWT token is generated for authentication.
2️⃣ Socket.io connects the user to a real-time communication channel.
3️⃣ Messages are stored in MongoDB and instantly broadcast to connected users.
4️⃣ The UI updates dynamically using React state and Socket.io events.

💡 Future Enhancements

🖼️ Image & file sharing
🔔 Push notifications
👥 Group chats
🕵️ Typing indicators and message seen status
📱 Mobile responsive design

👨‍💻 Author

Kunal
💻 Full Stack Developer | ❤️ Building Chat & AI Apps
📧 Email: your-email@example.com

🐙 GitHub: [your-github-link]
🌐 Portfolio: [your-portfolio-link]

🪪 License

This project is licensed under the MIT License — feel free to use, modify, and share it.
