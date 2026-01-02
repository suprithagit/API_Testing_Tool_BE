# 🚀 API Testing Tool — Backend

🔗 Live Application  
https://apitestingtoolbe-production.up.railway.app/

A lightweight Node.js and Express backend that works as a proxy server for API testing.  
It helps bypass CORS restrictions, forward external API requests, and store user data using Firebase Firestore.

## ✨ Features

- CORS-free API proxy for GET, POST, PUT, DELETE
- Secure Firebase Firestore integration
- Save and manage API requests per user
- Production-ready Railway deployment
- Lightweight, fast, and extensible

## 📂 Project Structure

API_TESTING_TOOL_BE/  
├── index.js  
├── package.json  
├── .gitignore  
├── README.md  
└── serviceAccountKey.json (DO NOT COMMIT)

## 🧰 Requirements

- Node.js v16 or higher
- Firebase project with Firestore enabled
- Firebase service account credentials

## 🛠️ Local Setup and Run

### Step 1: Navigate to backend directory

cd API_TESTING_TOOL_BE

### Step 2: Install dependencies

npm install

### Step 3: Configure Firebase credentials

See Firebase Configuration section below

### Step 4: Start the server

node index.js

Server runs on http://localhost:5000

## 🔥 Firebase Configuration

Never commit Firebase credentials to GitHub.

### Option 1: Local Development (File Method)

Place serviceAccountKey.json in the root directory at the same level as index.js  
Add serviceAccountKey.json to .gitignore

### Option 2: Production or Railway (Environment Variable Method)

The backend checks for an environment variable named FIREBASE_SERVICE_ACCOUNT  
Paste the entire JSON content of serviceAccountKey.json as the value  
The backend parses it automatically at runtime

## ☁️ Deployment on Railway

### Railway Settings

Root Directory: API_TESTING_TOOL_BE

### Environment Variables

FIREBASE_SERVICE_ACCOUNT = Full service account JSON  
PORT = Optional (Railway assigns automatically)

### Build and Start Commands

Build: npm install  
Start: node index.js

## 🔌 API Endpoints

### Health Check

GET /

Returns server status

### Proxy External API

POST /proxy

Request Body:
{
  "url": "https://api.example.com",
  "method": "GET",
  "headers": {},
  "body": {}
}

### Save API Request

POST /save-request

Request Body:
{
  "userId": "user123",
  "requestData": {}
}

### Delete Saved Request

DELETE /delete-saved-request

Request Body:
{
  "userId": "user123",
  "itemId": "requestId"
}

## 📦 Dependencies

- express – Web server framework
- axios or node-fetch – HTTP client for proxying
- firebase-admin – Firebase Admin SDK
- cors – Cross-Origin Resource Sharing
- dotenv – Environment variable management

## 🔒 Security Notes

Never commit serviceAccountKey.json  
Always use environment variables in production  
Backend acts as a secure API gateway

## 👩‍💻 Author

Supritha RP

## ⭐ Support

Star the repository if you find it useful  
Fork and enhance it  
Use it as a base for your own API testing tools
