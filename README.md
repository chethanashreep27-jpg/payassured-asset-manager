# PayAssured Asset Manager

A full-stack IT asset and software subscription management application built for the PayAssured internship assignment.

## 1. Overview
Manage employees, IT assets, assignments, subscriptions, renewals, recurring costs and dashboard alerts.

## 2. Technology Stack
- Frontend: React, Vite, JavaScript, Recharts
- Backend: Python, Flask, Flask-SQLAlchemy, Flask-CORS
- Database: MySQL 8+ (SQLite fallback for quick local demo)
- Timezone: Asia/Kolkata (IST)

## 3. Features
Dashboard with 12 metrics and charts; employee directory; asset CRUD, search and assignment; subscription CRUD and renewal; upcoming renewal and warranty alerts; license utilization and expense calculations.

## 4. Folder Structure
See `frontend/`, `backend/`, `db/`, `screenshots/`, and `tests/`.

## 5. Prerequisites
Python 3.10+, Node.js 18+, npm, and MySQL 8+.

## 6. Database Setup
Create a MySQL database and tables by running `db/schema.sql`, then load sample records using `db/seed.sql`.

## 7. Backend Setup
```bash
cd backend
python -m venv .venv
# Windows: .venv\\Scripts\\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
copy .env.example .env
# Edit DATABASE_URL in .env with your MySQL username/password
python app.py
```
The API runs at `http://localhost:5000`. With no `.env`, the app uses a local SQLite database for a quick smoke test.

## 8. Frontend Setup
```bash
cd frontend
npm install
copy .env.example .env
npm run dev
```
Open the local URL printed by Vite. Set `VITE_API_URL` if the backend is hosted elsewhere.

## 9. Environment Variables
Backend: `DATABASE_URL`, `FLASK_DEBUG`, `PORT`. Frontend: `VITE_API_URL`. Never commit `.env` files.

## 10. API Endpoints
- Employees: `POST/GET /employees`, `GET /employees/{id}`, `PATCH /employees/{id}`
- Assets: `POST/GET /assets`, `GET /assets/{id}`, `PATCH /assets/{id}`, `POST /assets/{id}/assign`, `POST /assets/{id}/unassign`
- Subscriptions: `POST/GET /subscriptions`, `GET /subscriptions/{id}`, `PATCH /subscriptions/{id}`, `POST /subscriptions/{id}/renew`
- Dashboard: `GET /dashboard/summary`, `GET /dashboard/expenses`, `GET /dashboard/upcoming-renewals`
- Health: `GET /health`

## 11. Business Rules
Unique employee IDs/emails and asset codes; positive purchase/subscription costs; valid warranty and renewal dates; active employees only for assignment; no assignment of maintained/retired assets; license counts validated; renewal dates advanced using calendar months via `relativedelta`.

## 12. Financial Calculations
Only Active subscriptions count toward recurring costs. Monthly equivalent is billing cost divided by 1, 3, 6 or 12 based on billing cycle. Annual equivalent is monthly equivalent multiplied by 12. Unused license monthly cost is monthly equivalent multiplied by unused license fraction.

## 13. Sample Data
Seed data contains 5 employees, 10 assets and 8 subscriptions. Sample dates include near-term warranty expiries and subscription renewals; review dates relative to the assignment date and update sample dates if using this project later.

## 14. Screenshots and Submission
Add 4–6 screenshots to `screenshots/` after running the app: Dashboard, IT Asset List, IT Asset Detail, Subscription List, Subscription Detail. Update this README with any deployment URL and submit the public GitHub repository URL using the candidate details requested in the assignment.

## Known implementation notes
- The frontend provides the required page navigation and API-driven dashboard data. Some edit controls are intentionally minimal; the API supports PATCH operations for extending full edit forms.
- The included seed SQL is for MySQL. If using the SQLite fallback, create tables by starting the Flask app and add sample data through the UI/API or use MySQL for the supplied seed script.
