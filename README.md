# Tasklane

Tasklane is a web-based task management application built with **FastAPI**, **SQLite**, and **WebSockets**. It provides a task board with real-time updates, user authentication, role-based access control, task due dates, and activity/trend information.

> Tasklane is a task-management application. The supplied source code does not demonstrate an AI or machine-learning model.

## Features

- User registration, login, and logout.
- Role-based access control with administrator, manager, and viewer roles.
- Task creation, editing, deletion, and status changes.
- Task statuses: `todo`, `doing`, and `done`.
- Real-time task-board updates through WebSockets.
- Due-date support and task activity/trend data.
- SQLite database storage.
- FastAPI health endpoint and automatically generated API documentation.

## Technology stack

- Python
- FastAPI
- Uvicorn
- SQLite
- WebSockets
- HTML, CSS, and JavaScript
- python-dotenv

## Project structure

```text
Tasklane/
├── main.py                 # FastAPI application and server entry point
├── database.py             # SQLite connection and task data operations
├── rbac.py                 # Role-based access-control policy
├── requirements.txt        # Python dependencies
├── .env.example            # Environment-variable template
├── .gitignore              # Files that should not be committed
├── LICENSE                 # MIT License
├── README.md
├── index.html              # Standalone/root HTML file included in the source
└── templates/
    ├── index.html          # Main HTML page served by the application
    ├── app.js              # Main client-side application logic
    ├── pages.js            # Page-related client-side logic
    ├── styles.css          # Application styling
    ├── calendar.html       # Calendar page
    └── my-tasks.html       # My Tasks page
```

The FastAPI application serves its web interface from the `templates/` directory.

## Requirements

- Python 3.10 or newer (Python 3.11+ recommended).
- Git, if you want to clone and manage the project with Git.
- Windows PowerShell, macOS Terminal, or a Linux shell.

## Run locally on Windows

### 1. Open the project

Extract the project ZIP, then open the project folder in Visual Studio Code. In VS Code, select **Terminal → New Terminal** and use PowerShell.

### 2. Create and activate a virtual environment

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

If PowerShell prevents activation in the current terminal, run this once in that terminal and activate again:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```powershell
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Create your local environment file

```powershell
Copy-Item .env.example .env
```

Open `.env` in VS Code and replace the example email addresses and passwords. Generate a new session-signing secret by running:

```powershell
python -c "import secrets; print(secrets.token_urlsafe(48))"
```

Copy the generated value into `TASKLANE_SECRET_KEY` in `.env`.

Example `.env` variable names:

```dotenv
TASKLANE_HOST=127.0.0.1
PORT=8765
TASKLANE_DB_PATH=tasklane.db
TASKLANE_SECRET_KEY=replace-with-a-new-random-secret
ADMIN_EMAIL=admin@example.com
ADMIN_PASSWORD=replace-with-a-strong-password
MANAGER_EMAIL=manager@example.com
MANAGER_PASSWORD=replace-with-a-strong-password
```

Use your own strong passwords and a newly generated secret. Do not commit `.env` to GitHub. The application requires `TASKLANE_SECRET_KEY` to be set before startup.

The administrator account is created or updated from `ADMIN_EMAIL` and `ADMIN_PASSWORD` when the application starts. The manager account is optional and is created or updated when both `MANAGER_EMAIL` and `MANAGER_PASSWORD` are supplied.

### 5. Start the application

```powershell
python main.py
```

Open the application in your browser:

- Application: <http://127.0.0.1:8765>
- Interactive API documentation: <http://127.0.0.1:8765/docs>
- Health check: <http://127.0.0.1:8765/api/health>

To stop the local server, press `Ctrl+C` in the terminal.

The application creates its SQLite database automatically at the path configured by `TASKLANE_DB_PATH`. By default, the database file is `tasklane.db` in the project folder. Keep this local database out of version control.

## Configuration

| Variable | Purpose | Default / required |
|---|---|---|
| `TASKLANE_HOST` | Local interface address for the server | `127.0.0.1` |
| `PORT` | Server port | `8765` |
| `TASKLANE_DB_PATH` | SQLite database path | `tasklane.db` |
| `TASKLANE_SECRET_KEY` | Signs session cookies | Required |
| `ADMIN_EMAIL` | Initial administrator email | Optional, but recommended |
| `ADMIN_PASSWORD` | Initial administrator password | Optional, but recommended |
| `MANAGER_EMAIL` | Initial manager email | Optional |
| `MANAGER_PASSWORD` | Initial manager password | Optional |

The source also accepts `TASKLANE_ADMIN_EMAIL`, `TASKLANE_ADMIN_PASSWORD`, `TASKLANE_MANAGER_EMAIL`, and `TASKLANE_MANAGER_PASSWORD` as alternatives to the corresponding `ADMIN_*` and `MANAGER_*` variables.

## Main API routes

| Method | Route | Purpose |
|---|---|---|
| `POST` | `/api/auth/signup` | Register a viewer account |
| `POST` | `/api/auth/login` | Sign in |
| `POST` | `/api/auth/logout` | Sign out |
| `GET` | `/api/me` | Get the current user |
| `GET` | `/api/health` | Health check |
| `GET` | `/api/admin/users` | List users (administrator access) |
| `PATCH` | `/api/admin/users/{user_id}/access` | Update user access (administrator access) |
| `GET` | `/api/tasks` | Get tasks |
| `GET` | `/api/tasks/trends` | Get task trend data |
| `POST` | `/api/tasks` | Create a task |
| `PATCH` | `/api/tasks/{task_id}` | Edit a task |
| `PATCH` | `/api/tasks/{task_id}/move` | Change task status |
| `DELETE` | `/api/tasks/{task_id}` | Delete a task |
| WebSocket | `/ws` | Real-time task-board connection |

Authentication and permissions are enforced by the application. See `main.py` and `rbac.py` for the implementation.

## Upload to GitHub using VS Code

1. Create an empty repository on GitHub. Do not initialize it with another README, `.gitignore`, or license if you are uploading this project folder.
2. Open the extracted project folder in VS Code.
3. Review `.gitignore` and confirm that `.env`, local database files, and virtual environments are excluded.
4. In the VS Code terminal, run:

```powershell
git init
git add .
git status
```

Review the staged files. Confirm that `.env`, `tasklane.db`, `.venv`, and other local database files are not listed.

Then commit and connect the repository:

```powershell
git commit -m "Initial Tasklane project"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
git push -u origin main
```

Replace the URL with your own GitHub repository URL. Complete GitHub authentication if prompted.

For later updates:

```powershell
git add .
git commit -m "Describe your update"
git push
```

## Security notes

- Never commit `.env`, passwords, session-signing keys, or private configuration.
- Never commit a populated local SQLite database unless you have reviewed it and intentionally decided to publish its contents.
- `.gitignore` does not remove files that Git is already tracking. If a secret or database was committed previously, remove it from tracking, rotate the secret, and review the repository history.
- Use HTTPS and a production-appropriate secret-management method when deploying.
- The included local startup configuration binds to `127.0.0.1`. Review host, cookie, database, and deployment settings before exposing the application publicly.

## License

This project is distributed under the MIT License. See [LICENSE](LICENSE) for details.
