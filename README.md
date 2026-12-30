# Flask Account Dashboard

A small web app for practicing registration, sign-in and account management with Python. Flask-WTF validates form input, Flask-Login manages sessions and SQLAlchemy stores user records.

## Try it locally

Use a local test database and sample accounts. The app is a learning project and needs an authorization review before public deployment.

```sh
git clone https://github.com/dev16-cpu/FullStackProject.git
cd FullStackProject
python -m venv venv
```

Activate the environment with `source venv/bin/activate` on macOS or Linux, or `.\venv\Scripts\Activate.ps1` in Windows PowerShell. Then install the dependencies.

```sh
python -m pip install -r requirements.txt
```

Create a local `.env` file in the project root. Set `DATABASE_URL=sqlite:///demo.db` for a local SQLite database and set `SECRET_KEY` to a unique random value. You can generate the value with `python -c "import secrets; print(secrets.token_hex(32))"`.

```sh
python -m flask --app app run
```

Start at [Register](http://127.0.0.1:5000/register). Create a test account, [sign in](http://127.0.0.1:5000/login) and open the dashboard to try changing the email address. The app creates its database tables at startup.

## Follow a registration request

| Step | Source | Responsibility |
| --- | --- | --- |
| 1 | [Registration page](templates/register.html) | Collect the account details |
| 2 | [Form](form.py) | Validate the username, email and password confirmation |
| 3 | [Routes](app.py) | Process the form and start the sign-in flow |
| 4 | [User model](model/users.py) | Hash passwords with bcrypt and store account records |
| 5 | [Dashboard](templates/dashboard.html) | Show account actions after sign-in |
