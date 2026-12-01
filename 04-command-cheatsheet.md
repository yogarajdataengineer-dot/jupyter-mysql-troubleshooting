# 04. Command Cheat Sheet

## PowerShell

| Task | Command |
|---|---|
| Check Python | `python --version` |
| Create venv | `python -m venv venv` |
| Activate venv | `.\venv\Scripts\Activate.ps1` |
| Leave venv | `deactivate` |
| Install packages | `pip install -r requirements.txt` |
| Start Jupyter | `jupyter notebook` |
| Stop Jupyter | `Ctrl + C` in the server window |
| Allow scripts (once) | `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` |

## Notebook shortcuts

| Action | Keys |
|---|---|
| Run cell | Shift + Enter |
| Save | Ctrl + S |
| Command mode | Esc |
| New cell below | B (in command mode) |
| Delete cell | D D (in command mode) |
| Restart kernel | Kernel, then Restart Kernel |

## Python / SQL in a cell

| Task | Code |
|---|---|
| Show databases | `pd.read_sql("SHOW DATABASES", engine)` |
| Query a table | `pd.read_sql("SELECT * FROM db.table LIMIT 5", engine)` |
| Install in the notebook's own Python | `%pip install jupysql pymysql` |
| Load SQL magic | `%load_ext sql` |
| Use SQL magic | `%sql SHOW DATABASES;` |
| Which Python is this? | `import sys; print(sys.executable)` |

## Common errors

| Error | Meaning | Fix |
|---|---|---|
| `SyntaxError` | Non-Python text in a code cell | Remove it, or use `%sql` / `pd.read_sql` |
| `No active connection` | `%sql` before connecting | Run the connection cell first |
| `Line magic function %sql not found` | SQL extension missing or not loaded | `%pip install jupysql`, restart, `%load_ext sql` |
| `ModuleNotFoundError` | Package not in this environment | `%pip install <name>`, restart kernel |
| `Access denied for user` | Wrong MySQL password or user | Retype password; check the user |
| `Can't connect to MySQL server` | MySQL is not running | `Start-Service MySQL80` in PowerShell |
