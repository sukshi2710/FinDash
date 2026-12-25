# Pro-Finance Dashboard

**Role-Based Financial Transaction & Analytics Platform (Django)**

![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-MVT-092E20?logo=django&logoColor=white)
![SQLite](https://img.shields.io/badge/Database-SQLite%20%2F%20PostgreSQL-003B57)
![RBAC](https://img.shields.io/badge/Security-RBAC%20Protected-2EA44F)

**Pro-Finance Dashboard** is a role-based financial tracking and analytics web application built with **Django**. Going beyond standard CRUD operations, it demonstrates production-oriented backend patterns including **database-level aggregation**, **time-series monthly trend truncation**, **soft-delete audit preservation**, and **dual-layer Role-Based Access Control (RBAC)**.

---

## Table of Contents

- [Roles & Permissions (RBAC)](#roles--permissions-rbac)
- [Core Features & Technical Design](#core-features--technical-design)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Setup & Installation](#setup--installation)
- [Configuration & Security Notes](#configuration--security-notes)
- [Author](#author)

---

## Roles & Permissions (RBAC)

Access is enforced across three organizational roles using Django's built-in Groups and permission checks:

| Capability | Admin | Analyst | Viewer |
| :--- | :---: | :---: | :---: |
| View KPIs (Net Balance, Total Income, Total Expense) | Yes | Yes | Yes |
| View Transaction Ledger & Search by Category | Yes | Yes | No |
| Analyze Monthly Trends & Category Summaries | Yes | Yes | No |
| Create Financial Records | Yes | No | No |
| Perform Soft Deletes | Yes | No | No |

---

## Core Features & Technical Design

### 1. Database-Level Financial Aggregation
All financial totals and trends are computed directly inside the database layer using the Django ORM rather than in Python loops:
- **Dynamic KPIs:** Uses `Sum` and `aggregate` to compute Total Income, Total Expense, and Net Balance (`Income - Expense`) in real time.
- **Monthly Trend Analysis:** Uses `TruncMonth` with `annotate` to group transactions chronologically and generate period-over-period summaries.

### 2. Dual-Layer Security Guards
- **Template / UI Layer:** Conditionally renders action buttons and analytics panels based on the authenticated user's role so unauthorized controls stay hidden.
- **View / Backend Layer:** Protects every sensitive endpoint (such as creation and deletion routes) with `@login_required` and `@user_passes_test` decorators, preventing unauthorized direct URL access or privilege escalation.

### 3. Production Data Patterns
- **Soft Delete (`is_deleted = True`):** Preserves financial audit trails by flagging removed records instead of permanently erasing rows, filtering active views automatically.
- **Multi-Field Search:** Uses Django `Q` objects for flexible, case-insensitive filtering across transaction categories and descriptions.
- **Pagination:** Slices ledger views with Django's `Paginator` (5 records per page) to keep response times consistent as transaction volume grows.

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Backend Framework** | Python 3.8+, Django (MVT Architecture) |
| **Database** | SQLite (default local setup), PostgreSQL-ready for production |
| **Authentication & RBAC** | Django Auth (`User`, `Group`, `@login_required`, `@user_passes_test`) |
| **Frontend** | Django Templates (HTML5, CSS3) |

---

## Project Structure

```text
finance-dashboard/
├── core/                  # Project settings, root URL routing, WSGI/ASGI config
├── dashboard/
│   ├── migrations/        # Database schema migrations
│   ├── templates/         # Role-aware HTML templates
│   ├── admin.py           # Django admin registrations
│   ├── models.py          # Transaction schema & soft-delete fields
│   ├── urls.py            # App-level URL patterns
│   └── views.py           # RBAC-protected views, ORM aggregations & pagination
├── manage.py              # Django CLI utility
└── requirements.txt       # Python dependencies
```

*(Note: `db.sqlite3`, `venv/`, and `.env` are generated locally and excluded from version control via `.gitignore`.)*

---

## Setup & Installation

### Prerequisites
- **Python 3.8+**
- **pip**

### 1. Clone the Repository & Create a Virtual Environment
```bash
git clone <your-repository-url>
cd finance-dashboard

python -m venv venv

# Windows
venv\Scripts\activate

# macOS / Linux
source venv/bin/activate
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
# Or, if installing directly:
pip install django
```

### 3. Apply Database Migrations
```bash
python manage.py makemigrations
python manage.py migrate
```

### 4. Create an Admin Account & Run the Server
```bash
python manage.py createsuperuser
python manage.py runserver
```

### 5. Configure RBAC Groups
1. Open the Django Admin panel at `http://127.0.0.1:8000/admin`.
2. Navigate to **Authentication and Authorization → Groups** and create the following three groups (match exact casing):
   - `Admin`
   - `Analyst`
   - `Viewer`
3. Assign users to their respective group to test role-specific dashboard views and permissions.

---

## Configuration & Security Notes

- **Currency:** Configured for Indian Rupee (₹) formatting.
- **Data Retention:** Soft deletes are enforced by default to prevent accidental loss of financial records.
- **Production Deployment:** Before deploying publicly, set `DEBUG = False`, load `SECRET_KEY` and `ALLOWED_HOSTS` from environment variables, and migrate from SQLite to PostgreSQL.

---

## Author

**Sukshith P**  
MCA Student | Atria Institute of Technology
