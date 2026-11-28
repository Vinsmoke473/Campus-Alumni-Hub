# Campus-Alumni-Hub

# 🎓 Campus-Alumni-Hub: Full-Stack Alumni & Student Networking Platform

**Campus-Alumni-Hub** is a full-stack MERN (MongoDB, Express.js, React.js, Node.js) web application engineered to bridge the gap between alumni, current students, and faculty members. It provides a unified digital ecosystem for career mentorship, job referrals, institutional event management, and peer-to-peer networking.

---

## 📖 Project Overview & Problem Statement

### The Challenge
Once students graduate, communication between alumni and their alma mater often fragments across disconnected social media groups. As a result, current students miss out on valuable industry mentorship, internship referrals, and career guidance, while institutions struggle to organize reunions and track alumni achievements.

### The Solution
**Campus-Alumni-Hub** centralizes institutional networking into a secure, role-aware platform where:
* **Alumni** can give back by posting job openings, mentoring juniors, and reconnecting with batchmates.
* **Students** can discover career paths, request 1-on-1 mentorship, and apply for alumni-referred roles.
* **Faculty & Admins** can announce workshops, guest lectures, and annual alumni reunions.

---

## 🏗️ System Architecture

```text
+-------------------------------------------------------------------+

|                     Client Tier (React.js + Bootstrap)            |
|   - Responsive SPA UI         - Protected Routes & Role Views     |
|   - Directory Search/Filters  - Real-time Forms & State Mgmt      |
+---------------------------------+---------------------------------+
                                  | RESTful API (JSON over HTTPS)
                                  | Authorization: Bearer <JWT>
+---------------------------------v---------------------------------+

|                   Server Tier (Node.js + Express.js)              |
|   - JWT Auth Middleware       - Role-Based Access Control (RBAC)  |
|   - REST Controllers          - Input Validation & Error Handling |
+---------------------------------+---------------------------------+
                                  | Mongoose ODM
+---------------------------------v---------------------------------+

|                     Database Tier (MongoDB)                       |
|   - Users (Alumni/Student)    - Jobs & Internships                |
|   - Events & RSVPs            - Mentorship Requests & Forums      |
+-------------------------------------------------------------------+
```

---

## ✨ Key Features

* **🔍 Searchable Alumni Directory:** Filter and connect with graduates by graduation batch, department, company, job role, or geographic location.
* **💼 Dedicated Job & Internship Board:** Alumni can post verified job openings and referral links, enabling students and fellow graduates to discover and apply for opportunities.
* **🤝 Structured Mentorship Program:** Students can browse alumni mentors based on domain expertise (e.g., Software Engineering, Data Science, Higher Studies) and send mentorship requests.
* **📅 Events & Reunions Calendar:** Centralized hub for upcoming campus reunions, technical workshops, webinars, and guest lectures with event details and registration.
* **💬 Direct Messaging System:** Private peer-to-peer messaging allowing students and alumni to coordinate mock interviews, resume reviews, and networking chats.
* **🗣️ Community Discussion Forum:** Topic-based discussion threads for sharing interview experiences, industry trends, and academic advice.
* **🔐 Secure Role-Based Authentication:** Stateless authentication powered by **JSON Web Tokens (JWT)** and **bcrypt** password hashing, separating permissions for Students, Alumni, and Administrators.

---

## 🛠️ Technology Stack

### Frontend
* **Core:** HTML5, CSS3, JavaScript (ES6+)
* **Library:** React.js (Component-based architecture, React Hooks, React Router)
* **Styling:** Bootstrap 5 (Responsive mobile-first grid and UI components)

### Backend
* **Runtime & Framework:** Node.js, Express.js (RESTful API architecture)
* **Database & ODM:** MongoDB, Mongoose (Schema modeling and data validation)

### Security & DevOps
* **Authentication:** JSON Web Tokens (JWT), bcryptjs
* **Version Control & CI/CD:** Git, GitHub, GitHub Actions

---

## 📂 Project Structure

```text
Campus-Alumni-Hub/
 ├── client/                     # React.js Frontend
 │    ├── public/                # Static assets & index.html
 │    ├── src/
 │    │    ├── components/       # Reusable UI components (Navbar, Cards, Modals)
 │    │    ├── pages/            # Directory, Jobs, Events, Mentorship, Forum, Profile
 │    │    ├── context/          # Auth & global state management
 │    │    ├── services/         # Axios API integration with JWT headers
 │    │    └── App.js            # Main routing & layout
 │    └── package.json
 │
 ├── server/                     # Node.js & Express Backend
 │    ├── config/                # MongoDB connection setup
 │    ├── controllers/           # Route business logic (auth, jobs, events, users)
 │    ├── middleware/            # JWT verification & role authorization
 │    ├── models/                # Mongoose schemas (User, Job, Event, Message, Post)
 │    ├── routes/                # Express REST API endpoints
 │    └── server.js              # Express app entry point
 │
 ├── .env.example                # Environment variable template
 ├── package.json                # Root scripts (concurrently)
 └── README.md
```

---

## 🚀 Installation & Local Setup

### Prerequisites
* **Node.js** (`v18+` recommended) and **npm**
* **MongoDB** (Local instance or a free **MongoDB Atlas** cloud cluster)

### Step 1: Clone the Repository
```bash
git clone https://github.com
cd Campus-Alumni-Hub
```

### Step 2: Install Dependencies
Install packages for both the backend server and React client:
```bash
# Install root & server dependencies
npm install
cd server && npm install

# Install client dependencies
cd ../client && npm install
cd ..
```

### Step 3: Configure Environment Variables
Create a `.env` file inside the root (or `server/`) directory and add the following variables:
```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_super_secret_jwt_signing_key
NODE_ENV=development
```

### Step 4: Run the Application
Start both the Express backend (`localhost:5000`) and React frontend (`localhost:3000`) concurrently:
```bash
npm run dev
```
Open your browser and navigate to **`http://localhost:3000`**.

---

## 🔌 Core API Endpoints Overview

| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/register` | Public | Register a new Student or Alumni account |
| `POST` | `/api/auth/login` | Public | Authenticate user and issue JWT token |
| `GET` | `/api/users/alumni` | Private | Fetch and filter verified alumni profiles |
| `GET` / `POST` | `/api/jobs` | Private | Browse job listings or post a new referral |
| `GET` / `POST` | `/api/events` | Private | View upcoming campus events or create an event |
| `POST` | `/api/mentorship` | Private | Send or respond to a mentorship request |
| `GET` / `POST` | `/api/forum` | Private | Read or publish community forum discussions |

---

## 🎯 Usage Guide

1. **Onboarding:** Sign up by selecting your role (**Student** or **Alumni**) along with your graduation year and department.
2. **Networking:** Use the **Alumni Directory** to search graduates by company or domain and initiate a conversation via **Messages**.
3. **Career Growth:** Students can apply to listings on the **Job Board** or request guidance through the **Mentorship Program**.
4. **Engagement:** Stay updated on college reunions and webinars via the **Events Calendar** or participate in Q&A threads in the **Discussion Forum**.

---

## 🔮 Future Enhancements

* **LinkedIn OAuth & Profile Sync:** One-click login and automatic work-experience synchronization.
* **Real-Time WebSockets (Socket.io):** Instant live chat notifications and online presence indicators.
* **Resume Review & AI Matching:** Automated mentor-mentee matching based on shared career interests and skills.
* **Admin Analytics Dashboard:** Visual metrics tracking alumni employment distribution and placement referrals.

---

## 🤝 Contributing

Contributions are welcome! To propose an enhancement or bug fix:
1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/AmazingFeature`).
3. Commit your changes (`git commit -m "Add AmazingFeature"`).
4. Push to your branch (`git push origin feature/AmazingFeature`).
5. Open a Pull Request.

---

## 📜 License

This project is licensed under the **MIT License** — see the `LICENSE` file for details.


