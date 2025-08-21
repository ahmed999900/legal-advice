# Repository Overview

- **Name**: legal-advice
- **Language/Runtime**: Node.js (Express)
- **Entry Point**: app.js
- **Package Manager**: npm
- **Start Script**: npm start
- **Env File**: config/.env (sensitive; excluded by .gitignore)
- **Uploads Dir**: uploads/ (excluded by .gitignore)

## Structure
- **config/**: environment configuration (dotenv)
- **controller/**: route handlers
- **db/**: database connection
- **errors/**: custom error classes
- **middleware/**: Express middleware (auth, uploads, validators, etc.)
- **models/**: Mongoose models
- **routes/**: Express routes (index mounts others)
- **utils/**: helpers (cloudinary, email, validation)
- **uploads/**: static files served and test subfolders

## Notes
- **Security**: Uses helmet-like protections via xss-clean, hpp, express-mongo-sanitize, rate limiter, compression, CORS.
- **Sockets**: Socket.io server attached to HTTP server in app.js.
- **Swagger**: YAML scaffold present but commented out.
- **MongoDB**: Connection via db/dbConnection.js using URI from config/.env.

## Recommended Git settings
- **.gitignore**: Added to exclude node_modules, uploads, env files, logs, build outputs, and editor files.
- **Default branch**: main

## How to run locally
1. npm install
2. Create config/.env based on existing keys
3. npm start