#API Testing Tool — Backend

A lightweight Node.js/Express proxy server that handles API requests for the frontend, bypassing CORS restrictions and managing Firestore data.

📂 Contents

Requirements

Local Setup & Run

Firebase Configuration (Important)

Deployment (Railway)

Endpoints

Requirements

Node.js: v16+

Firebase Project: Service account credentials required.

Local Setup & Run
Navigate to the backend directory:

Bash

cd API_TESTING_TOOL_BE
Install dependencies:

Bash

npm install
Secure your credentials (See Firebase Configuration below).

Start the server:

Bash

node index.js
The server runs on port 5000 by default.

Firebase Configuration (Important)
For security, this project supports two ways to load Firebase credentials. Do not commit serviceAccountKey.json to GitHub.

1. Local Development (File Method)
Place your serviceAccountKey.json file in this directory (same level as index.js).

Ensure this file is added to .gitignore.

2. Production / Railway (Environment Variable Method)
The app is configured to check for an environment variable named FIREBASE_SERVICE_ACCOUNT.

If found, it parses the JSON string from this variable instead of looking for the file.

Deployment (Railway)
This backend is ready for Railway. Follow these configuration steps:

Root Directory: In your Railway Service Settings, set the Root Directory to: API_TESTING_TOOL_BE (or your specific backend folder name).

Environment Variables: Go to the Variables tab in Railway and add:

FIREBASE_SERVICE_ACCOUNT: Paste the entire content of your serviceAccountKey.json file here.

PORT: (Optional) Railway sets this automatically.

Build & Start Commands:

Build: npm install

Start: node index.js

Endpoints
GET /

Health check. Returns server status.

POST /proxy

Forwards external API requests.

Body: { "url": "...", "method": "GET", "headers": {}, "body": {} }

POST /save-request

Saves a request to Firestore users collection.

Body: { "userId": "...", "requestData": { ... } }

DELETE /delete-saved-request

Removes a saved request from Firestore.

Body: { "userId": "...", "itemId": "..." }

Dependencies
express: Web server framework.

axios / node-fetch: HTTP clients for proxying.

firebase-admin: Interaction with Firestore and Auth.

cors: Cross-Origin Resource Sharing middleware.

dotenv: Environment variable management.

---

Code author: Supritha RP

