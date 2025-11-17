# MERN Chat - Socket.io Real-Time Chat Scaffold

This scaffold includes a simple real-time chat app using Socket.io, Express and MongoDB on the server, and React (Vite) on the client.

Features included:
- Real-time messaging (global room)
- Username-based registration/login (simple)
- Online users list (basic)
- Typing indicator
- Message persistence with MongoDB (basic)
- Private messaging and rooms events supported (server & client hooks)

## Run locally
1. Install server deps
   ```bash
   cd server
   npm install
   cp .env.example .env
   # edit .env to set MONGO_URI
   npm run dev
   ```
2. Install client deps
   ```bash
   cd client
   npm install
   npm run dev
   ```

Client expects API at `VITE_API_URL` or default `http://localhost:5000`.

This is a scaffold for Week 5 assignment. Optional improvements: file/image upload UI, read receipts, message reactions, private chat UI, channels UI, browser notifications, sound notifications, better reconnection handling, authentication with JWT, and deploying to cloud.

