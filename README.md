# Rock-Paper-Scissors Multiplayer (Node + Socket.IO)

This is a simple multiplayer Rock–Paper–Scissors demo using Express and Socket.IO. It is intended to be deployed as a Node web service (for example on Render.com).

Features:
- Create or join rooms by ID
- Quick matchmaking (Find Match)
- Real-time move selection and results
- Score tracking per session (in-memory)

How to run locally:
1. Install dependencies:
   ```
   npm install
   ```
2. Start the server:
   ```
   npm start
   ```
3. Open http://localhost:3000 in two browsers or tabs and create/join the same room to play.

Deploying to Render.com:
1. Push this repository to GitHub (or GitLab).
2. On Render, create a new Web Service and connect your repo.
3. Use the following settings:
   - Environment: Node
   - Build command: (leave blank) or `npm install`
   - Start command: `npm start`
4. Render will provide a URL. Open it, then open the same room from two devices or share the URL with a friend and use a room ID to play.

Notes:
- This demo stores rooms in memory. For production or persistent matches, back the rooms state with a database.
- Render supports WebSockets out of the box; no extra config is needed for Socket.IO.
- Keep an eye on scaling: this simple example assumes small numbers of concurrent games.

Enjoy!