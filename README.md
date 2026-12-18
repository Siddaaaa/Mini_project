# 🐾 Pawsome — Pet Care Tracker Web Application

A full-stack **MERN** (MongoDB, Express.js, React, Node.js) web application for managing pet profiles and daily care schedules — including feedings, veterinary appointments, medications, and grooming routines — with real-time dashboard metrics, multi-criteria filtering, and automatic cascade deletion.

![Node.js](https://img.shields.io/badge/Node.js-18%2B-339933?logo=node.js&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-4.19-000000?logo=express&logoColor=white)
![React](https://img.shields.io/badge/React-18.3-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-5.2-646CFF?logo=vite&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Atlas%20%7C%20Memory-47A248?logo=mongodb&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-v4-06B6D4?logo=tailwindcss&logoColor=white)

---

## ✨ Features

- **Real-Time Care Dashboard (`/`)**: Live summary cards for **Total Pending Tasks**, **Vet Visits Scheduled**, and **Registered Pets** that recalculate immediately without page reloads.
- **Pet Profile Management (`/pets`)**: Register pets with name, species, breed, and age; view per-pet pending task counts; and remove profiles with **automatic cascade deletion** of all associated tasks.
- **Comprehensive Task Directory (`/tasks`)**: Filterable tabular view of pending and completed tasks by **Status**, **Category**, and **Pet**, with one-click status toggles and deletion.
- **Global Quick-Action Modals**: Add a new pet or schedule a new care task from anywhere in the app via the sticky header.
- **Vibrant Light UI**: Responsive layout styled with Tailwind CSS v4, Lucide React icons, and centralized CSS custom properties in `frontend/src/App.css`.
- **Zero-Config & Cloud DB Support**: Connects directly to **MongoDB Atlas** via `.env` and automatically falls back to `mongodb-memory-server` for instant offline local runs.

---

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 18, Vite 5, React Router DOM v6, Axios, Tailwind CSS v4 (`@tailwindcss/vite`), Lucide React |
| **Backend** | Node.js, Express.js, Mongoose ODM, CORS, dotenv |
| **Database** | MongoDB Atlas (cloud) / `mongodb-memory-server` (local fallback) |

---

## 📂 Project Structure

```text
pet-care-tracker/
├── README.md
├── PROJECT_DOCUMENTATION.md
├── backend/
│   ├── .env                         # Environment variables (PORT, NODE_ENV, MONGODB_URI)
│   ├── package.json                 # Backend scripts (start, dev, seed, clear)
│   ├── server.js                    # Express entry point, middleware & error handling
│   ├── seed.js                      # Optional sample data seeder
│   ├── clear.js                     # Utility script to wipe all records
│   ├── config/
│   │   └── db.js                    # Mongoose connection & in-memory fallback
│   ├── models/
│   │   ├── Pet.js                   # Pet Mongoose schema
│   │   └── Task.js                  # Task Mongoose schema (ObjectId ref to Pet)
│   ├── controllers/
│   │   ├── petController.js         # Pet CRUD & cascade delete logic
│   │   └── taskController.js        # Task CRUD, filters, upcoming query & toggle
│   └── routes/
│       ├── petRoutes.js             # /api/pets routes
│       └── taskRoutes.js            # /api/tasks routes
└── frontend/
    ├── index.html                   # HTML shell & Google Fonts (Inter, Outfit)
    ├── package.json                 # Frontend scripts (dev, build, preview)
    ├── vite.config.js               # Vite config & /api proxy to port 5000
    └── src/
        ├── main.jsx                 # React DOM root
        ├── index.css                # Tailwind CSS v4 import
        ├── App.css                  # Centralized vibrant light theme tokens
        ├── App.jsx                  # Router, global state & modal layout
        ├── api/
        │   └── client.js            # Axios client & API helpers
        ├── components/
        │   ├── Header.jsx           # Sticky top bar with live stats & actions
        │   ├── Sidebar.jsx          # Navigation links & Pet Radio Filter
        │   ├── AddPetModal.jsx      # Pet registration modal
        │   └── AddTaskModal.jsx     # Task scheduling modal
        └── pages/
            ├── Dashboard.jsx        # Summary metrics, filters & upcoming schedule
            ├── PetsPage.jsx         # Pet profile card grid
            └── TasksPage.jsx        # Filterable task directory table
```

---

## 🔌 REST API Endpoints

Base URL: `http://localhost:5000/api`

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/health` | Health check returning server status and timestamp |
| `GET` | `/api/pets` | Fetch all pets sorted newest-first with `pendingTaskCount` |
| `POST` | `/api/pets` | Register a new pet (`name`, `species`, `breed?`, `age?`) |
| `DELETE` | `/api/pets/:id` | Delete a pet and **cascade delete** all associated tasks |
| `GET` | `/api/tasks` | Fetch all tasks (supports `?status=`, `?category=`, `?pet=` filters) |
| `GET` | `/api/tasks/upcoming` | Fetch pending tasks where `dueDate >= today`, populated & sorted ascending |
| `POST` | `/api/tasks` | Create a new task linked to a validated pet ID |
| `PATCH` | `/api/tasks/:id/toggle` | Toggle task status between `pending` and `completed` |
| `DELETE` | `/api/tasks/:id` | Permanently delete a task |

---

## 🚀 Getting Started

### Prerequisites
- **Node.js** (v18 or higher) and **npm**

### 1. Clone the Repository
```bash
git clone https://github.com/Siddaaaa/Mini_project.git
cd Mini_project
```

### 2. Configure Environment Variables
Create or edit `backend/.env`:

```env
PORT=5000
NODE_ENV=development

# Option A: Instant zero-config in-memory database
MONGODB_URI=memory

# Option B: Connect to MongoDB Atlas
# MONGODB_URI=mongodb+srv://<username>:<password>@<cluster>.mongodb.net/petcare?retryWrites=true&w=majority
```

### 3. Install Dependencies
```bash
# Backend dependencies
cd backend
npm install

# Frontend dependencies
cd ../frontend
npm install
```

### 4. Run Locally (Two Terminals)

**Terminal 1 — Start Backend API (`http://localhost:5000`)**
```bash
cd backend
npm run dev
```

**Terminal 2 — Start Frontend Dev Server (`http://localhost:3000`)**
```bash
cd frontend
npm run dev
```

Open **[http://localhost:3000](http://localhost:3000)** in your browser.

---

## 🧰 Available Scripts

| Directory | Command | Description |
| :--- | :--- | :--- |
| `backend/` | `npm run dev` | Run Express server with Nodemon auto-reload |
| `backend/` | `npm start` | Run Express server in production mode |
| `backend/` | `npm run seed` | Seed database with sample pets and care tasks |
| `backend/` | `npm run clear` | Delete all pets and tasks from the database |
| `frontend/` | `npm run dev` | Start Vite dev server on `http://localhost:3000` |
| `frontend/` | `npm run build` | Compile production bundle into `frontend/dist/` |
| `frontend/` | `npm run preview` | Preview the production build locally |

---

## 🎨 Customizing the Theme

All UI colors, radii, and shadows are defined as CSS variables at the top of `frontend/src/App.css` (`:root`), making it easy to change the accent color or surfaces from a single file.

---

## 👥 Authors

- **Siddharth Setlur** (`1JT24CS147`)
- **Tushar P Rao** (`1JT24CS166`)

*Department of Computer Science and Engineering, Jyothy Institute of Technology (VTU Mini Project — BCS586)*
