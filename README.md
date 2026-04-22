# Fire & Emergency Services — FCMS
## Fire Call Management System (FCMS)

---

## Project Structure

```
FCMS/
├── frontend/
│   └── src/
│       └── App.jsx          # React frontend (single-file app)
└── backend/
    ├── main.py              # FastAPI backend
    └── requirements.txt     # Python dependencies
```

---

## Backend Setup (FastAPI)

### Prerequisites
- Python 3.10+

### Installation

```bash
cd backend
pip install -r requirements.txt
```

### Run

```bash
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

### API Documentation
- Swagger UI: http://localhost:8000/api/docs
- ReDoc: http://localhost:8000/api/redoc

### Key API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/dashboard/stats` | Real-time KPIs |
| GET | `/api/fire-calls` | List fire call incidents |
| POST | `/api/incidents` | Register new incident |
| PATCH | `/api/incidents/{id}` | Update incident (dispatch, closure) |
| GET | `/api/special-calls` | List special call incidents |
| GET | `/api/personnel` | List all personnel |
| POST | `/api/attendance` | Mark attendance |
| GET | `/api/groups` | List response groups |
| POST | `/api/groups` | Create response group |
| GET | `/api/reports/incident-summary` | Generate summary report |

---

## Frontend Setup (React + Vite)

### Prerequisites
- Node.js 18+
- npm or yarn

### Installation

```bash
# Create Vite project
npm create vite@latest frontend -- --template react
cd frontend

# Install dependencies
npm install recharts lucide-react

# Replace src/App.jsx with the provided App.jsx
# Replace src/index.css with empty or minimal styles

npm run dev
```

### Build for Production

```bash
npm run build
```

---

## Modules Overview

### 1. Dashboard
- Real-time KPI cards (active incidents, personnel on duty, avg response time)
- Weekly incident trend bar chart
- Call type pie chart
- Hourly response time line chart
- Live incident feed

### 2. Fire Call Module
- Register new fire calls (ERSS/112, Command Centre, Direct)
- Fire class reference (A/B/C/D/K/Electrical)
- Severity assessment (Minor/Medium/Major/High Alert)
- Full incident lifecycle: Registered → Dispatched → On Scene → Returning → Closed
- Incident detail view with tabs (Overview, Dispatch, On-Scene, Closure)

### 3. Special Call Module
- Register non-fire emergencies
- Categories: Animal Rescue, Human/Accident Rescue, Dead Body Recovery, Tree Cutting, Miscellaneous
- Same incident lifecycle workflow as fire calls

### 4. Admin / Fire Station Module
- **Attendance**: Daily roll call with shift assignment and status (Present/Absent/On Leave/On Duty)
- **Response Groups**: Create and manage shift-based response teams with vehicle assignment
- **Vehicles**: Fleet management with availability status

### 5. MIS & Reports
- Key performance indicators (turnout time, travel time, on-scene duration, closure time)
- Monthly incident volume charts
- Report generation (Incident Summary, Daily, Monthly, Custom)
- Date range filtering

---

## Technology Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 18, Recharts, Lucide React, Tailwind CSS (via CDN) |
| Backend | FastAPI, SQLAlchemy, Pydantic v2 |
| Database | SQLite (dev) → PostgreSQL (production) |
| Auth (future) | JWT / OAuth2 |
| Maps (future) | Leaflet.js / Google Maps API |

---

## Future Integration Points (per FRS)

1. **ERSS (112)** — Auto-ingest distress calls via API
2. **MDT (Mobile Data Terminal)** — Real-time field data sync
3. **GPS Tracking** — Vehicle location and geofence-based auto-arrival
4. **HRMS** — Personnel data sync
5. **Inventory Module** — Auto-deduct consumables on closure
6. **Analytics** — Advanced KPI dashboards

---

## Database
The backend uses **SQLite** by default (`fcms.db` in the same directory).
For production, change `DATABASE_URL` in `main.py` to a PostgreSQL connection string:

```python
DATABASE_URL = "postgresql://user:password@localhost/fcms"
```
Install `psycopg2`:
```bash
pip install psycopg2-binary
```
