# 🌊 FloatChat - Ocean Dashboard

**Marine Data Management & Analytics System**

A full-stack web application for monitoring and managing ocean float sensor data, designed as a comprehensive Database Management System (DBMS) project.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Architecture](#architecture)
- [Database Schema](#database-schema)
- [Screenshots](#screenshots)
- [Team & Contributions](#team--contributions)

---

## 🎯 Overview

FloatChat is a comprehensive marine data management system that enables researchers to:
- Monitor ocean float devices in real-time
- Track environmental sensor data (temperature, salinity, pressure, oxygen)
- Manage alerts and anomalies
- Generate analytics and reports
- Assign floats to researchers
- Log maintenance activities
- Execute SQL queries safely

This project demonstrates advanced database concepts including complex queries, JOINs, aggregations, statistical functions, and real-time data management.

---

## ✨ Features

### 🛟 Float Management
- Real-time status tracking (Active, Offline, Maintenance)
- Location-based monitoring
- Deployment history
- Offline float detection

### 📊 Sensor Data Analytics
- Multi-parameter environmental monitoring
- Historical data trends
- Zone-based comparisons
- Statistical analysis (averages, variance, extremes)

### 🚨 Alert System
- Automated anomaly detection
- Alert categorization and prioritization
- Resolution tracking
- Alert analytics and statistics

### 📈 Reports & Dashboards
- Interactive dashboards with charts
- Zone volatility analysis
- Temperature and salinity trends
- Daily environmental summaries
- Custom SQL query execution

### 👨‍🔬 Researcher Management
- Researcher profiles and organizations
- Float assignment tracking
- Workload distribution analysis

### 🔧 Maintenance Logging
- Maintenance history tracking
- Issue and fix documentation
- Monthly maintenance statistics

### 💻 SQL Console
- Safe, read-only query execution
- Query templates library
- Database schema exploration
- Real-time query results

---

## 🛠 Technology Stack

### Backend
- **Python 3.11+** - Core programming language
- **Flask** - RESTful API framework
- **PostgreSQL** - Primary database (via Supabase)
- **psycopg2** - PostgreSQL adapter
- **Flask-CORS** - Cross-origin resource sharing

### Frontend
- **React 18** - UI framework
- **TypeScript** - Type-safe JavaScript
- **Vite** - Build tool and dev server
- **Tailwind CSS** - Utility-first styling
- **shadcn/ui** - Component library
- **Recharts** - Data visualization
- **React Router** - Client-side routing
- **Axios** - HTTP client
- **TanStack Query** - Data fetching and caching

### Database
- **Supabase** - PostgreSQL hosting
- **6 Core Tables** - Normalized schema design
- **Foreign Key Relationships** - Referential integrity
- **Indexes** - Optimized query performance

---

## 📁 Project Structure

```
floatchat-ocean-dashboard/
├── backend/                    # Flask REST API
│   ├── app.py                 # Main application entry
│   ├── config.py              # Configuration management
│   ├── database.py            # Database connection
│   ├── SQL_QUERIES.py         # SQL queries reference
│   ├── pyproject.toml         # Python dependencies
│   ├── README.md              # Backend documentation
│   ├── API_DOC.md             # API testing guide
│   └── routes/                # API route modules
│       ├── floats.py          # Float management
│       ├── sensor_data.py     # Sensor data APIs
│       ├── alerts.py          # Alert management
│       ├── reports.py         # Analytics & reports
│       ├── researchers.py     # Researcher management
│       ├── maintenance.py     # Maintenance logging
│       └── sql_console.py     # SQL execution
│
├── frontend/                   # React TypeScript UI
│   ├── src/
│   │   ├── components/        # Reusable UI components
│   │   │   ├── ui/           # shadcn/ui components
│   │   │   ├── AppSidebar.tsx
│   │   │   ├── DashboardLayout.tsx
│   │   │   └── NavLink.tsx
│   │   ├── pages/            # Application pages
│   │   │   ├── Home.tsx      # Dashboard
│   │   │   ├── FloatStatus.tsx
│   │   │   ├── DataManagement.tsx
│   │   │   ├── Alerts.tsx
│   │   │   ├── Reports.tsx
│   │   │   ├── Researchers.tsx
│   │   │   ├── Maintenance.tsx
│   │   │   ├── SqlConsole.tsx
│   │   │   └── Trends.tsx
│   │   ├── lib/              # Utilities
│   │   │   ├── api.ts        # API client
│   │   │   └── utils.ts      # Helper functions
│   │   ├── types/            # TypeScript types
│   │   └── App.tsx           # Main app component
│   ├── package.json          # Frontend dependencies
│   ├── vite.config.ts        # Vite configuration
│   └── README.md             # Frontend documentation
│
└── README.md                  # This file
```

---

## 🚀 Getting Started

### Prerequisites

- **Python 3.11+** installed
- **Node.js 18+** and npm/bun installed
- **PostgreSQL** database (Supabase account)
- **Git** for version control

### 1. Clone the Repository

```bash
git clone https://github.com/Mrinal-Chauhan/floatchat-ocean-dashboard.git
cd floatchat-ocean-dashboard
```

### 2. Backend Setup

```bash
# Navigate to backend
cd backend

# Create virtual environment (optional but recommended)
python -m venv venv

# Activate virtual environment
# Windows PowerShell:
venv\Scripts\Activate.ps1
# Windows CMD:
venv\Scripts\activate.bat
# Linux/Mac:
source venv/bin/activate

# Install dependencies
pip install -e .

# Create .env file with your Supabase credentials
# Copy .env.example to .env and fill in your values:
# DB_HOST=your-project.supabase.co
# DB_PORT=5432
# DB_NAME=postgres
# DB_USER=postgres
# DB_PASSWORD=your-password

# Run the backend server
python app.py
```

Backend will run on `http://localhost:5000`

### 3. Frontend Setup

```bash
# Navigate to frontend (from project root)
cd frontend

# Install dependencies
npm install
# or if using bun:
bun install

# Start development server
npm run dev
# or:
bun dev
```

Frontend will run on `http://localhost:5173`

### 4. Access the Application

Open your browser and navigate to:
- **Frontend**: http://localhost:5173
- **Backend API**: http://localhost:5000/api

---

## 🏗 Architecture

### System Architecture

```
┌─────────────────┐
│   React UI      │ ← User Interface (Port 5173)
│   (Frontend)    │
└────────┬────────┘
         │
         │ HTTP/REST
         ▼
┌─────────────────┐
│   Flask API     │ ← Business Logic (Port 5000)
│   (Backend)     │
└────────┬────────┘
         │
         │ SQL Queries
         ▼
┌─────────────────┐
│   PostgreSQL    │ ← Data Storage (Supabase)
│   (Database)    │
└─────────────────┘
```

### Data Flow

1. **User Interaction** → React components
2. **API Requests** → Axios client calls Flask endpoints
3. **Data Processing** → Flask routes handle business logic
4. **Database Operations** → psycopg2 executes SQL queries
5. **Response** → JSON data returned to frontend
6. **UI Update** → React components re-render with new data

---

## 🗄 Database Schema

### Tables

#### 1. **floats**
Primary table for ocean float devices
- `float_id` (PK)
- `float_name`
- `location`
- `status` (active/offline/maintenance)
- `deployed_on`
- `last_reported`

#### 2. **sensor_data**
Environmental sensor readings
- `data_id` (PK)
- `float_id` (FK → floats)
- `timestamp`
- `temperature`
- `salinity`
- `pressure`
- `oxygen`

#### 3. **researchers**
Researcher information
- `researcher_id` (PK)
- `name`
- `organization`
- `email`

#### 4. **float_assignment**
Float-to-researcher mapping
- `assignment_id` (PK)
- `researcher_id` (FK → researchers)
- `float_id` (FK → floats)
- `assigned_on`

#### 5. **alerts**
System alerts and anomalies
- `alert_id` (PK)
- `float_id` (FK → floats)
- `alert_type`
- `alert_message`
- `alert_time`
- `resolved` (boolean)

#### 6. **maintenance_log**
Maintenance records
- `log_id` (PK)
- `float_id` (FK → floats)
- `issue`
- `fix_action`
- `resolved_on`

### Entity Relationships

```
researchers ──< float_assignment >── floats
                                      │
                                      ├──< sensor_data
                                      ├──< alerts
                                      └──< maintenance_log
```

---

## 📸 Screenshots

### Dashboard
Real-time overview of all float statistics and recent activity

### Float Status
Interactive map and status monitoring

### Analytics & Reports
Charts and graphs for data visualization

### SQL Console
Custom query execution with syntax highlighting

---

## 📊 Key SQL Concepts Demonstrated

✅ **Complex SELECT Queries** - Multi-table data retrieval  
✅ **JOIN Operations** - INNER, LEFT, RIGHT joins  
✅ **Aggregation Functions** - AVG, COUNT, MIN, MAX, SUM  
✅ **GROUP BY & HAVING** - Data grouping and filtering  
✅ **Subqueries** - Nested query patterns  
✅ **Window Functions** - RANK, ROW_NUMBER  
✅ **Date/Time Operations** - INTERVAL, DATE functions  
✅ **Statistical Functions** - VARIANCE, STDDEV  
✅ **INSERT/UPDATE/DELETE** - Full CRUD operations  
✅ **Foreign Keys** - Referential integrity  
✅ **Indexes** - Query optimization  

---

## 🎓 Academic Highlights

### DBMS Concepts Covered

1. **Database Design**
   - Normalized schema (3NF)
   - Entity-Relationship modeling
   - Foreign key constraints

2. **SQL Operations**
   - 60+ different queries
   - Complex JOINs and subqueries
   - Aggregate and statistical functions

3. **Real-World Application**
   - Marine monitoring use case
   - Time-series data management
   - Alert and notification system

4. **Performance Optimization**
   - Indexed columns
   - Efficient query design
   - Connection pooling

5. **Security**
   - SQL injection prevention
   - Parameterized queries
   - Input validation

---

## 🔧 Development

### Running Tests

```bash
# Backend tests
cd backend
python -m pytest

# Frontend tests
cd frontend
npm test
```

### Building for Production

```bash
# Backend
cd backend
pip install -e .

# Frontend
cd frontend
npm run build
```

### Environment Variables

#### Backend (.env)
```env
DB_HOST=your-project.supabase.co
DB_PORT=5432
DB_NAME=postgres
DB_USER=postgres
DB_PASSWORD=your-password
FLASK_ENV=production
FLASK_PORT=5000
```

#### Frontend (.env)
```env
VITE_API_URL=http://localhost:5000/api
```

---

## 📚 Documentation

- [Backend API Documentation](./backend/README.md)
- [Frontend Documentation](./frontend/README.md)
- [API Testing Guide](./backend/API_DOC.md)
- [SQL Queries Reference](./backend/SQL_QUERIES.py)

---

## 🤝 Team & Contributions

### Project Team
- **Mrinal Chauhan**
- **Harsh Verma**
- **Chetna Jain**
- **Kanishka**

### Course Information
- **Course**: Database Management Systems (Semester 3)
- **Institution**: [Your Institution Name]
- **Academic Year**: 2024-2025

---

## 🌟 Features Highlights

- ✅ **60+ REST API Endpoints** - Complete CRUD operations
- ✅ **6 Database Tables** - Fully normalized schema
- ✅ **Complex SQL Queries** - JOINs, aggregations, analytics
- ✅ **Real-time Monitoring** - Live data updates
- ✅ **Interactive Dashboards** - Charts and visualizations
- ✅ **Role-based Management** - Researcher assignments
- ✅ **Alert System** - Automated anomaly detection
- ✅ **SQL Console** - Safe query execution
- ✅ **Responsive Design** - Mobile-friendly UI
- ✅ **Type-safe Code** - TypeScript implementation

---

## 📝 License

This project is developed for academic purposes as part of the DBMS course curriculum.

---

## 📞 Support & Contact

For issues, questions, or contributions:
- **GitHub Issues**: [Create an issue](https://github.com/Mrinal-Chauhan/floatchat-ocean-dashboard/issues)
- **Email**: [Your Email]
- **Project Repository**: https://github.com/Mrinal-Chauhan/floatchat-ocean-dashboard

---

## 🙏 Acknowledgments

- Thanks to our DBMS course instructor for guidance
- Supabase for database hosting
- shadcn/ui for beautiful components
- OpenAI for development assistance

---

**Made with 🌊 for DBMS Semester 3 Project**

*Demonstrating the power of modern full-stack development and database management*
