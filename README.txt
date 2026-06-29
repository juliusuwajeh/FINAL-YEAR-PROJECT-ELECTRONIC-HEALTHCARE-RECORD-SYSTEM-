# EHS — Electronic Healthcare System
### Pan-Atlantic University · Django + PostgreSQL + HTML/CSS/JS

---

## Project Structure

```
ehs_project/
├── ehs/                  ← Django project config (settings, urls, wsgi)
├── users/                ← Custom user model + auth (login, register, profile)
├── patients/             ← Patient registration & management
├── appointments/         ← Appointment scheduling
├── records/              ← Electronic medical records (EMR)
├── prescriptions/        ← Prescription writing & dispensing
├── analytics/            ← Dashboard & statistics
├── static/
│   ├── css/main.css      ← All styling
│   └── js/main.js        ← Sidebar, tabs, charts, alerts
├── templates/            ← All HTML templates
│   ├── base.html         ← Master layout with sidebar
│   ├── auth/             ← Login, register, profile, user list
│   ├── dashboard/        ← Dashboard index
│   ├── patients/         ← List, detail, form
│   ├── appointments/     ← List, detail, form
│   ├── records/          ← List, detail, form
│   └── prescriptions/    ← List, form
├── requirements.txt
├── manage.py
├── .env                  ← Your secret config (never commit this)
└── setup.sh              ← One-click setup script
```

---

## STEP-BY-STEP SETUP INSTRUCTIONS

### Prerequisites — Install these first if you haven't

| Tool | Download |
|------|----------|
| Python 3.10+ | https://www.python.org/downloads/ |
| PostgreSQL 14+ | https://www.postgresql.org/download/ |
| Git | https://git-scm.com/ |

---

### STEP 1 — Set Up the PostgreSQL Database


### STEP 2 — Place the Project in Your IDE

Copy the `ehs_project/` folder to wherever you keep your projects, e.g.:
```
C:\Users\YourName\Documents\ehs_project\      (Windows)
/Users/yourname/Projects/ehs_project/          (Mac/Linux)
```

Open the folder in **VS Code** or **PyCharm**.

---

### STEP 3 — Edit the `.env` File

Open `.env` in the project root and fill in your details:

```env
SECRET_KEY=change-this-to-any-long-random-string-50-chars
DEBUG=True
DB_NAME=ehs_db
DB_USER=postgres
DB_PASSWORD=your_postgres_password_here
DB_HOST=localhost
DB_PORT=5432
```

> **SECRET_KEY tip:** Generate one at https://djecrety.ir/ or just type 50 random characters.

---

### STEP 4 — Create a Virtual Environment

Open the **terminal** inside your project folder and run:

**Windows (Command Prompt):**
```cmd
python -m venv venv
venv\Scripts\activate
```

**Mac / Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

You'll see `(venv)` appear in your terminal prompt — this means it's active.

---

### STEP 5 — Install Dependencies

With the virtual environment active:
```bash
pip install -r requirements.txt
```

This installs Django, psycopg2 (PostgreSQL driver), Pillow, and other packages.

---

### STEP 6 — Run Database Migrations

This creates all the tables in your PostgreSQL database:

```bash
python manage.py makemigrations users
python manage.py makemigrations patients
python manage.py makemigrations appointments
python manage.py makemigrations records
python manage.py makemigrations prescriptions
python manage.py makemigrations analytics
python manage.py migrate
```

---

### STEP 7 — Create Your Admin Account

```bash
python manage.py createsuperuser
```

Enter a username, email, and password when prompted.
Then set the role to `admin` via the Django admin panel (Step 9).

---

### STEP 8 — Collect Static Files

```bash
python manage.py collectstatic
```

Type `yes` when prompted. This copies your CSS/JS to the `staticfiles/` folder.

---

### STEP 9 — Start the Server

```bash
python manage.py runserver
```

Open your browser and go to:
```
http://127.0.0.1:8000
```

You will be redirected to the login page.

---

### STEP 10 — Set Your User Role to Admin

1. Go to: `http://127.0.0.1:8000/admin/`
2. Log in with your superuser credentials
3. Click **Users** → click your username
4. Scroll to **EHS Info** section
5. Set **Role** to `Administrator`
6. Save

Now log out of `/admin/` and log in at the main site — you'll have full access.

---

## USER ROLES & WHAT THEY CAN DO

| Role | Can Do |
|------|--------|
| **Administrator** | Everything — create users, view all data |
| **Doctor** | Create medical records, write prescriptions, view patients |
| **Nurse** | Register patients, record vitals, view records |
| **Pharmacist** | View & dispense prescriptions |
| **Receptionist** | Register patients, schedule appointments |
| **Patient** | View own records (future portal feature) |

---

## CREATING STAFF ACCOUNTS

As admin, go to `http://127.0.0.1:8000/auth/users/` and click **Add User**.
Set the appropriate role for each staff member.

---

## COMMON ERRORS & FIXES

### `django.db.utils.OperationalError: could not connect to server`
→ PostgreSQL is not running. Start it:
- **Windows:** Open Services → find PostgreSQL → Start
- **Mac:** `brew services start postgresql`
- **Linux:** `sudo service postgresql start`

### `ModuleNotFoundError: No module named 'django'`
→ Your virtual environment is not active. Run:
- Windows: `venv\Scripts\activate`
- Mac/Linux: `source venv/bin/activate`

### `relation does not exist` error
→ You skipped migrations. Run `python manage.py migrate`

### Static files (CSS) not loading
→ Run `python manage.py collectstatic` and ensure `DEBUG=True` in `.env`

### `UNIQUE constraint failed: appointments_appointment.doctor_id, date, time`
→ That doctor already has an appointment at that exact time. Choose a different time slot.

---

## DEVELOPMENT WORKFLOW

Every time you resume work:
```bash
# 1. Activate virtual environment
source venv/bin/activate        # Mac/Linux
venv\Scripts\activate           # Windows

# 2. Start the server
python manage.py runserver

# 3. If you edited models, run migrations
python manage.py makemigrations
python manage.py migrate
```

---

## NEXT STEPS FOR YOUR PROJECT

These features can be added next:
- **Patient portal** — patients log in and view their own records
- **PDF export** — print prescriptions and medical summaries
- **SMS notifications** — appointment reminders via Twilio
- **Search & pagination** — for large patient lists
- **Audit logs** — track who changed what and when
- **Lab results module** — upload and link lab reports to records
