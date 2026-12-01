# Jupyter Notebook + MySQL on Windows: Setup and Troubleshooting Log

A hands-on record of setting up Jupyter Notebook on a Windows PC, connecting it to a local MySQL server, and fixing every problem met along the way. It is written as a case study: what was tried, what failed, why it failed, and how it was fixed.

| | |
|---|---|
| **Environment** | Windows 10/11, Windows PowerShell 5.1, Python 3.14, MySQL 8.0 (local) |
| **Tools** | Jupyter Notebook 7, pandas, SQLAlchemy, PyMySQL, jupysql |
| **Goal** | Run SQL against MySQL from a browser notebook, including `%sql` magic commands |

## Contents

| File | What it covers |
|---|---|
| [`docs/01-setup-guide.md`](docs/01-setup-guide.md) | Step-by-step creation of the Jupyter environment |
| [`docs/02-problems-and-troubleshooting.md`](docs/02-problems-and-troubleshooting.md) | Every problem faced, its cause, and the fix |
| [`docs/03-sql-magic-guide.md`](docs/03-sql-magic-guide.md) | How `%sql` and `%%sql` work, and how to make them load automatically |
| [`docs/04-command-cheatsheet.md`](docs/04-command-cheatsheet.md) | All commands in one place |
| [`docs/05-github-upload-guide.md`](docs/05-github-upload-guide.md) | Upload this project to GitHub: Option A (website) and Option B (Git commands) |
| [`notebooks/mysql_connection_template.ipynb`](notebooks/mysql_connection_template.ipynb) | Ready-to-use notebook with the working connection cells |
| `requirements.txt` | Python packages used |

## Problems solved at a glance

| # | Problem | Root cause | Fix |
|---|---|---|---|
| 1 | `SyntaxError: invalid syntax` on a pasted cell | Plain English text was pasted into the code cell | Keep only code in the cell |
| 2 | Confusion about `getpass("root")` | The text is only a prompt label, not the password | Use a clear label; type the real password in the box |
| 3 | `UsageError: No active connection` | `%sql` ran before any connection was made | Run the connection cell first |
| 4 | `use arunachalam` gave `SyntaxError` | A plain SQL line in a normal cell is read as Python | Use `%sql ...`, `%%sql`, or `pd.read_sql(...)` |
| 5 | `Line magic function %sql not found` | The SQL extension was not loaded or not installed in the notebook's own environment | Install with `%pip` inside the notebook, then `%load_ext sql` |
| 6 | `pip` installed to the wrong Python | The PowerShell tab had no `(venv)` active | Activate the venv, or use `%pip` inside the notebook |
| 7 | Needed to start and stop Jupyter safely | Closing a browser tab does not stop the server | Shut Down the notebook, then Ctrl + C in the server window |

## Quick start

```powershell
mkdir $HOME\jupyter-work
cd $HOME\jupyter-work
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
jupyter notebook
```

Then open `notebooks/mysql_connection_template.ipynb`, run the first cell, and type your MySQL password in the box that appears.

## Status

The plain pandas method (`pd.read_sql`) is verified working. The `%sql` magic fix is documented in the troubleshooting log; confirm it in your own environment after restarting the kernel.

## Security notes

- Never write a password inside a notebook. The template uses `getpass`, which asks each time and stores nothing.
- Clear cell outputs before uploading a notebook (Kernel, then Restart and Clear Outputs), because outputs can show database names or data.
- Never publish the `?token=...` Jupyter URL printed in the terminal.
