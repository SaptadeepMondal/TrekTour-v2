# TrekTour-v2 🏔️

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Vue.js](https://img.shields.io/badge/vuejs-%2335495e.svg?style=flat&logo=vuedotjs&logoColor=%234FC08D)
![Flask](https://img.shields.io/badge/flask-%23000.svg?style=flat&logo=flask&logoColor=white)
![Redis](https://img.shields.io/badge/redis-%23DD0031.svg?style=flat&logo=redis&logoColor=white)

TrekTour-v2 is a comprehensive, full-stack trekking tour management and booking platform. It provides a seamless experience for administrators to manage treks and staff, for staff to manage their assigned events, and for users to browse and book upcoming trekking adventures.

## 🌟 Features

TrekTour-v2 implements strict Role-Based Access Control (RBAC) to serve three distinct types of users:

### 🛡️ Admin Features
- **Dashboard:** Overview of system statistics.
- **Trek Management:** Create, update, and manage trekking events (location, difficulty, dates, capacity).
- **Staff Assignment:** Assign staff members to specific treks.
- **User & Staff Management:** View and manage all registered users and staff.
- **Booking Overview:** Monitor all bookings across the platform.

### 👷 Staff Features
- **Staff Dashboard:** Quick access to assigned tasks.
- **Assigned Treks:** View details of treks specifically assigned to them.
- **Trek Updates:** Update the status of their assigned treks.
- **Participant Management:** View and manage users booked for their treks.

### 🎒 User Features
- **User Dashboard:** Personalized user landing area.
- **Browse Treks:** Explore available trekking opportunities.
- **Make Bookings:** Seamlessly book slots for upcoming treks.
- **Booking History:** View past and current bookings.
- **Profile Management:** Manage personal details.

## 🛠️ Technology Stack

**Frontend:**
- [Vue.js 3](https://vuejs.org/) (Composition API)
- [Vite](https://vitejs.dev/) (Build tool)
- Vue Router (Routing & RBAC logic)

**Backend:**
- [Flask](https://flask.palletsprojects.com/) 3.1 (Python Web Framework)
- Flask-SQLAlchemy (ORM)
- Flask-RESTful (API Development)
- Flask-JWT-Extended (Authentication)
- Flask-Caching (Performance optimization)

**Background Processing:**
- [Celery](https://docs.celeryq.dev/) (Task Queue)
- [Redis](https://redis.io/) (Message Broker)

## 🚀 Getting Started

### Prerequisites
Make sure you have the following installed:
- [Node.js](https://nodejs.org/) (v16+)
- [Python](https://www.python.org/) (v3.9+)
- [Redis](https://redis.io/download) (Running on default port 6379)

### Backend Setup

1. Navigate to the backend directory:
   ```bash
   cd BackendFlask
   ```
2. Create and activate a virtual environment (recommended):
   ```bash
   python -m venv venv
   # On Windows
   venv\Scripts\activate
   # On macOS/Linux
   source venv/bin/activate
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Initialize and seed the database:
   ```bash
   python seed.py
   ```
5. Run the Flask development server:
   ```bash
   python app.py
   ```
6. **(Optional)** Start the Celery worker in a separate terminal:
   ```bash
   celery -A application.workers.celery worker -l info
   ```

### Frontend Setup

1. Navigate to the frontend directory:
   ```bash
   cd FrontendVue
   ```
2. Install Node dependencies:
   ```bash
   npm install
   ```
3. Run the Vite development server:
   ```bash
   npm run dev
   ```

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---
*Created by Saptadeep Mondal*
