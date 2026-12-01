# 01. Setup Guide: Creating the Jupyter Environment

All commands run in **Windows PowerShell**. Run one command at a time.

## Step 1: Check Python

```powershell
python --version
```

Expected: `Python 3.x.x`. If it says "not found", install Python from python.org and tick **Add python.exe to PATH** in the installer. Reopen PowerShell afterwards.

## Step 2: Create a project folder

```powershell
mkdir $HOME\jupyter-work
cd $HOME\jupyter-work
```

## Step 3: Create and activate a virtual environment

A virtual environment (venv) keeps this project's packages separate from the rest of the system.

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

The prompt now starts with `(venv)`. If PowerShell blocks the script, run this once and retry:

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

**Why it matters:** packages installed while `(venv)` is active go into the venv. Without it they go into the global Python, and the notebook cannot see them. This caused Problem 6 in the troubleshooting log.

## Step 4: Install Jupyter and the database packages

```powershell
pip install notebook pandas sqlalchemy pymysql jupysql
```

## Step 5: Start Jupyter

```powershell
jupyter notebook
```

The browser opens `http://localhost:8888/tree`. If it does not, copy the `http://localhost:8888/...?token=...` line from the terminal into the browser.

**Keep this PowerShell window open.** It is the Jupyter server. Use a second tab for any other commands.

## Step 6: Create the first notebook

1. Click **New**, then **Notebook**.
2. Select the **Python 3 (ipykernel)** kernel.
3. Type `print("Hello Jupyter")` in a cell and press **Shift + Enter**.
4. Save with **Ctrl + S**. The file appears as `Untitled.ipynb` in the project folder.

## Step 7: Connect to MySQL

Run this in the first cell and type the MySQL password when the box appears:

```python
import pandas as pd
from getpass import getpass
from sqlalchemy import create_engine
from sqlalchemy.engine import URL

password = getpass("MySQL root password: ")
engine = create_engine(URL.create(
    "mysql+pymysql", username="root", password=password,
    host="127.0.0.1", port=3306,
))

pd.read_sql("SHOW DATABASES", engine)
```

Notes:
- `127.0.0.1` means "this same PC". It never changes, unlike a network IP.
- `URL.create` handles special characters in passwords.
- Only the final line produces visible output, so a table of databases appears.

## Step 8: Run queries

```python
pd.read_sql("SELECT * FROM sakila.actor LIMIT 5", engine)
```

Write `database.table` in the query, so no `USE` statement is needed.

## Step 9: Close everything properly

1. **Ctrl + S** to save.
2. In the notebook, **File**, then **Shut Down Notebook**.
3. In the server PowerShell tab, press **Ctrl + C**, then type `y` if asked.
4. Leave the venv with `deactivate`.

## Next time

```powershell
cd $HOME\jupyter-work
.\venv\Scripts\Activate.ps1
jupyter notebook
```
