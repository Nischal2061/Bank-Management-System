# Bank-Management-System

This archive contains a small Django-based banking application and several standalone SQL scripts.

## Contents

```text
database/
├── bank_system/
│   ├── bank/
│   │   ├── migrations/          # Django database migrations
│   │   ├── models.py            # BankAccount and Transaction models
│   │   ├── views.py             # Registration, login, dashboard, deposits, withdrawals
│   │   ├── urls.py              # Bank application routes
│   │   ├── templates/bank/      # Login, registration and dashboard templates
│   │   └── static/style.css     # Basic page styling
│   ├── bank_system/             # Django project configuration
│   ├── db.sqlite3               # Included SQLite database
│   └── manage.py                # Django management entry point
├── database.sql                 # Creates a bank_db database
├── ecommerce.sql                # Creates ecommerce_db and its tables
├── student.sql                   # Creates a student database and table
└── bank_system1.sql              # Empty SQL file
```

The archive also contains a `.venv` directory. It is an environment from the original machine and is not required; create a fresh virtual environment on your computer instead.

## Banking application

The Django application currently provides:

- Customer registration with a username and password.
- Automatic creation of a bank account for a newly registered user.
- Customer login and logout.
- A dashboard showing the logged-in username, account number and balance.
- Deposit and withdrawal actions.
- Transaction records for deposits and withdrawals.

### Technology

- Python
- Django 6.0.1
- SQLite (the configured database backend)
- PyMySQL 1.1.2 (imported by the Django settings file)
- HTML and CSS

> **Database configuration note:** Although the settings file imports PyMySQL, the active `DATABASES` configuration uses SQLite and stores data in `bank_system/db.sqlite3`. The SQL scripts are separate examples and are not automatically connected to the Django application.

## Requirements

- Python 3.12 or newer (Django 6 requires a supported modern Python version).
- pip

## Run the Django application

Open a terminal and move into the Django project directory:

```bash
cd database/bank_system
```

Create and activate a virtual environment.

**Windows:**

```bash
py -m venv .venv
.venv\Scripts\activate
```

**macOS / Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install the dependencies:

```bash
python -m pip install --upgrade pip
pip install "Django==6.0.1" "PyMySQL==1.1.2"
```

Apply migrations:

```bash
python manage.py migrate
```

Start the development server:

```bash
python manage.py runserver
```

Open this address in your browser:

```text
http://127.0.0.1:8000/
```

The home page redirects to the login page. Use **Create account** to register a customer, then log in to access the dashboard.

To stop the server, press `Ctrl + C` in the terminal.

## Useful Django commands

Create an administrator account for Django's built-in admin site:

```bash
python manage.py createsuperuser
```

Run the development server and open the admin site at:

```text
http://127.0.0.1:8000/admin/
```

Check the project for configuration issues:

```bash
python manage.py check
```

## SQL scripts

These scripts are independent of the Django application. Run the relevant script using a MySQL client such as MySQL Workbench or the MySQL command-line client.

| File | Purpose |
|---|---|
| `database.sql` | Creates the `bank_db` database. |
| `ecommerce.sql` | Creates `ecommerce_db` and the `users`, `products`, `orders`, and `order_items` tables. |
| `student.sql` | Contains SQL to create a `student` database and a `student` table. |

Example using the MySQL command line:

```bash
mysql -u your_username -p < ecommerce.sql
```

Replace `your_username` with your MySQL username. Select the appropriate `.sql` file for the database you want to create.

## Important notes and limitations

- The manager login section displayed on the login page is currently only a second login form. The supplied Django views do not implement separate manager authentication or manager-only account-management features.
- The current dashboard view accepts deposit and withdrawal requests. It does not display transaction history, even though transaction records are saved.
- For a real banking system, do not use floating-point values for money. Use `DecimalField`, validate positive amounts, handle invalid input and insufficient funds, and use database transactions to protect balance updates.
- The included Django settings use a development secret key, `DEBUG = True`, and permissive `ALLOWED_HOSTS`. These settings must be changed before deployment.
- Do not publish the included database if it contains real or private user information.

## Project status

This README documents the files and behavior found in the supplied archive. It does not claim that features absent from the source code are implemented.
