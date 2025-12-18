# OCMS Backend (Node.js + Express + Sequelize + MySQL)

## Setup

1. Copy `.env.example` to `.env` and edit the DB credentials and JWT secret.
2. Install dependencies:
   ```bash
   npm install
   ```
3. Create the database in MySQL (if not already):
   ```sql
   CREATE DATABASE online_course_db;
   ```
4. Start server:
   ```bash
   npm run dev   # or npm start
   ```

The server will auto-sync models to MySQL on start (sequelize.sync({ alter: true })).
API base: http://localhost:5000/api
