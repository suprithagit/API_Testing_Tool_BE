🚀 API Testing Tool — Backend

🔗 Live Application
👉 https://apitestingtoolbe-production.up.railway.app/

A lightweight and secure Node.js + Express backend that acts as a proxy server for API testing.
It helps the frontend bypass CORS restrictions, forward external API requests, and persist user data using Firebase Firestore.

✨ Key Features

🔄 CORS-free API proxy for GET, POST, PUT, DELETE requests

🔐 Secure Firebase integration using service account credentials

💾 Save & manage API requests in Firestore

☁️ Production-ready deployment on Railway

⚡ Lightweight, fast, and easy to extend

📂 Project Structure
API_TESTING_TOOL_BE/
│
├── index.js
├── package.json
├── .gitignore
├── README.md
└── serviceAccountKey.json (❌ Do NOT commit)

🧰 Requirements

🟢 Node.js v16 or higher

🔥 Firebase Project

Firestore enabled

Service Account credentials

🛠️ Local Setup & Run
1️⃣ Navigate to backend directory
cd API_TESTING_TOOL_BE

2️⃣ Install dependencies
npm install

3️⃣ Configure Firebase credentials

👉 See Firebase Configuration section below.

4️⃣ Start the server
node index.js


📍 Server will run on http://localhost:5000

🔥 Firebase Configuration (Important)

⚠️ Never commit Firebase credentials to GitHub

This project supports two secure methods for loading Firebase credentials.

✅ Option 1: Local Development (File Method)

Place your serviceAccountKey.json file in the root directory
(same level as index.js)

Ensure .gitignore includes:

serviceAccountKey.json


✔ Best for local testing

✅ Option 2: Production / Railway (Environment Variable Method)

The app checks for an environment variable named:

FIREBASE_SERVICE_ACCOUNT


Paste the entire JSON content of serviceAccountKey.json as the value

The backend automatically parses it at runtime

✔ Best for cloud deployment

☁️ Deployment on Railway

This backend is Railway-ready 🚆

🔧 Railway Configuration
📁 Root Directory
API_TESTING_TOOL_BE

🔑 Environment Variables
Key	Value
FIREBASE_SERVICE_ACCOUNT	Full JSON content of serviceAccountKey
PORT	(Optional – Railway sets automatically)
🏗️ Build & Start Commands
Build: npm install
Start: node index.js

🔌 API Endpoints
🩺 Health Check
GET /


✔ Verifies server is running

🔄 Proxy External API
POST /proxy


Request Body

{
  "url": "https://api.example.com",
  "method": "GET",
  "headers": {},
  "body": {}
}


✔ Forwards requests to external APIs without CORS issues

💾 Save API Request
POST /save-request


Request Body

{
  "userId": "user123",
  "requestData": { }
}


✔ Stores request data in Firestore

🗑️ Delete Saved Request
DELETE /delete-saved-request


Request Body

{
  "userId": "user123",
  "itemId": "requestId"
}


✔ Removes a saved request from Firestore

📦 Dependencies
Package	Purpose
express	Web server framework
axios / node-fetch	HTTP client for proxying
firebase-admin	Firebase Admin SDK
cors	Cross-Origin Resource Sharing
dotenv	Environment variable management
🔒 Security Notes

❌ Never expose serviceAccountKey.json

✅ Always use environment variables in production

🔐 Backend acts as a secure gateway for API testing

👩‍💻 Author

Supritha RP
Backend Developer | Java & Full-Stack | AI-Driven Builder

📄 Convert this into a portfolio-quality project description

Just tell me 👍
