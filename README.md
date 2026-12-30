# Castillo_Activity3 — OOP Activity 3

**Student:** Mark Justine S. Castillo  
**Section:** BSIS 2B  
**Project:** Connecting Django to a new MariaDB database

This project follows the supplied activity sheet. You must run MariaDB locally, create the database, run migrations, and capture your own screenshots. The ZIP cannot create a database or screenshots on your computer automatically.

## Part A — Short answers

1. **What is MariaDB, and what must be running on your computer before Django can connect to it?**  
   MariaDB is a free, open-source database server that works like MySQL. The MariaDB service must be running on the computer before Django can connect to it.

2. **What do `import pymysql` and `pymysql.install_as_MySQLdb()` do, and why must they run before Django connects?**  
   `import pymysql` loads the PyMySQL package. `pymysql.install_as_MySQLdb()` makes PyMySQL act as the MySQLdb driver that Django's MySQL backend expects. They must run before Django loads the database backend so Django can find the database driver.

3. **In the `DATABASES` setting, explain what `NAME`, `USER`, `HOST`, and `PORT` each mean.**  
   `NAME` is the database name (`bsis_01`). `USER` is the MariaDB account (`root`). `HOST` is the computer running MariaDB (`127.0.0.1`). `PORT` is the port MariaDB listens on (`3306` by default).

4. **Why must you create the `bsis_01` database in MariaDB first, but you do not need to create its tables by hand?**  
   Django connects to an existing database but does not create the database itself. The `migrate` command creates the tables based on the project's models and Django's installed apps.

5. **After running `python manage.py migrate`, name two tables that Django creates in `bsis_01`, and say what each one stores.**  
   The `auth_user` table stores user account information, while the `django_migrations` table records which database migrations have been applied.

## Part B — Run the project (Windows)

### 1. Create and activate a virtual environment

Open a terminal in this folder:

```powershell
py -m venv venv
venv\Scripts\activate
```

### 2. Install packages

```powershell
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 3. Install and start MariaDB

Install MariaDB Server 10.11 or newer. For this activity, set the root password to `root` and use port `3306`. Make sure the MariaDB service is running.

### 4. Create the database

At the MariaDB prompt or in HeidiSQL, run:

```sql
CREATE DATABASE bsis_01 CHARACTER SET utf8mb4;
SHOW DATABASES;
```

Confirm that `bsis_01` appears in the list.

### 5. Create the app migration and apply migrations

The `school` app is already included in `INSTALLED_APPS` in `mysite/settings.py`.

```powershell
python manage.py makemigrations school
python manage.py migrate
```

The output should include `Applying school.0001_initial... OK`.

### 6. Add three student records

Open the Django shell:

```powershell
python manage.py shell
```

Enter these commands one at a time:

```python
from school.models import Student
Student.objects.create(student_id="BSIS2B-001", first_name="Pia", last_name="Condino")
Student.objects.create(student_id="BSIS2B-002", first_name="Deolosis Karl", last_name="Espiritu III")
Student.objects.create(student_id="BSIS2B-003", first_name="Sarah Ahmed", last_name="Khataan")
Student.objects.count()
```

The count should be `3`. Then exit:

```python
exit()
```

Use your actual classmates' names if your instructor expects a different set.

### 7. Check the records in MariaDB

At the MariaDB prompt or in HeidiSQL:

```sql
USE bsis_01;
SHOW TABLES;
SELECT * FROM school_student;
```

You should see the `school_student` table and the three records.

## Screenshots required by the activity

Save clear screenshots in a folder named `screenshots`:

1. MariaDB prompt or HeidiSQL showing the service/database connection.
2. `SHOW DATABASES;` showing `bsis_01`.
3. Migration output showing `school.0001_initial` was applied.
4. Django shell showing `Student.objects.count()` returns `3`.
5. MariaDB showing the tables.
6. MariaDB showing all rows from `school_student`.

## GitHub submission

Create a **public** repository named `Castillo_Activity3`. Upload the project files and the `screenshots` folder. Do not upload `venv`. The `.gitignore` file already excludes it. Submit your repository link in the instructor's submission box.

**Important:** The database password `root` is included because it is the exact lab value specified in the activity sheet. Do not reuse it for a real or public production database.
