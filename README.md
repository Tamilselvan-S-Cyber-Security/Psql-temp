# psql-temp

**PostgreSQL Flask Default Templates** - Ready-to-use templates for Flask applications with PostgreSQL.

*Developed BY Tamilselvan Cyber security Researcher*

---

## Advantages

- **Quick Start** - Generate full Flask apps with PostgreSQL in seconds
- **4 Ready Templates** - College Management, Auth Logs, Admissions, Custom
- **Custom Builder** - Add fields with Integer, String, or Checkbox types
- **Connection Guide** - Auto-generated `connections_guid.txt` and `.env.example` for every project
- **Professional UI** - Bootstrap 5, responsive HTML templates
- **Production Ready** - Proper DB schema, form handling, flash messages

---

## Installation

### Install from PyPI (recommended)

```bash
pip install psql-temp
```

### Install for development (local / editable)

```bash
git clone <repository-url>
cd psql-temp
pip install -e .
```

---

## Templates

| # | Template | Description |
|---|----------|-------------|
| 1 | **College Management System** | Departments, students, faculty management |
| 2 | **Authentication Log Management** | Login/logout, auth logs, activity tracking |
| 3 | **College Admission Registrations** | Courses, applicants, application forms |
| 4 | **Custom Template** | Choose options 1–3, add custom fields (Integer/String/Checkbox) |

---

## Usage

### Interactive CLI

```bash
psql-temp
```

- Select template 1–4
- For **Custom (4)**: Choose from options 1, 2, 3; enter `0` to add custom fields; `Y` to create

### Direct template selection

```bash
psql-temp 1 -o ./my_project     # College Management
psql-temp 2 -o ./auth_project   # Auth Log
psql-temp 3 -o ./admission      # Admission
psql-temp --custom              # Custom builder
```

### Run generated project

```bash
cd my_project
copy .env.example .env          # Windows
# cp .env.example .env          # Linux/Mac
# Edit .env with your DATABASE_URL, DB_HOST, DB_NAME, etc.
python run.py
```

### Python API

```python
from psql_temp import create_app
from psql_temp.db import get_db_connection

app = create_app('college_management')  # or 'auth_log', 'admission', 'custom'
```

---

## Environment

Each generated project includes `connections_guid.txt` and `.env.example`.

Copy `.env.example` to `.env` and set:

```
DATABASE_URL=postgresql://user:password@host:5432/dbname
# or
DB_HOST=localhost
DB_PORT=5432
DB_NAME=your_db
DB_USER=postgres
DB_PASSWORD=your_password
FLASK_SECRET_KEY=your-secret-key
```

---


