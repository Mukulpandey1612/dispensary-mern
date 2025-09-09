# College Dispensary Management

A **full-stack MERN (MongoDB, Express, React, Node.js) project** designed for managing dispensary facilities, medicines, and hospital-related operations.  
This system provides a modern interface for managing patients, medicines, and hospital records efficiently.

---

## Features

- Manage medicines & stock
- Manage hospitals & dispensaries
- Patient management system
- RESTful API backend (Node + Express)
- Modern UI with React (Vite + Material UI)
- MongoDB database with Mongoose

## Tech Stack

- Frontend: React, Vite, Material UI
- Backend: Node.js, Express.js
- Database: MongoDB (Mongoose ODM)
- Tools: Git, GitHub, npm

## Project Structure

```bash
dispensary-mern-system/
├── backend/              # Node.js + Express + MongoDB (REST APIs)
│   ├── models/           # Mongoose schemas
│   ├── routes/           # Express routes
│   ├── controllers/      # Business logic
│   ├── config/           # Database & environment setup
│   └── server.js         # Entry point
│
└── frontend/             # React (Vite + Material UI)
    ├── src/
    │   ├── components/   # Reusable UI components
    │   ├── pages/        # App pages (Dashboard, Patients, etc.)
    │   ├── services/     # API calls (Axios)
    │   ├── App.jsx       # Main React App
    │   └── index.jsx     # Entry point
    └── package.json
```
---
### Clone this Repository
```bash
git clone https://github.com/your-username/dispensary-mern.git
cd dispensary-mern

```
### Setup Backend
```bash
cd backend
npm install
npm start
```
### Setup Frontend
```bash
cd frontend
npm install
npm run dev
```
