# 02. Problems Faced and Troubleshooting Methods

Each entry follows the same pattern: **Symptom, Cause, Fix, Lesson.**

---

## Problem 1: `SyntaxError: invalid syntax` on a pasted cell

**Symptom**

```
Cell In[4], line 19
    WHERE I PAST AND RUN IT
          ^
SyntaxError: invalid syntax
```

**Cause:** the cell contained the correct Python code plus an extra line of plain English that had been copied together with the code. Python tried to read the English words as code.

**Fix:** delete everything in the cell except the code. The last line should be `pd.read_sql("SHOW DATABASES", engine)`.

**Lesson:** read the line number in the error. It points to exactly which line Python could not understand.

---

## Problem 2: Confusion about `getpass("root")`

**Symptom:** the cell used `password = getpass("root")` and it was unclear whether `root` was the password.

**Cause:** the text inside `getpass(...)` is only the **label** shown above the password box. It is not the password.

**Fix:** use a clear label, `getpass("MySQL root password: ")`, and type the real password into the box that appears. Nothing is shown as you type, which is normal.

**Lesson:** never put a real password inside the quotes. It would be saved in the notebook file.

---

## Problem 3: `UsageError: No active connection`

**Symptom**

```
UsageError: No active connection.
To fix it: Pass a valid connection string ...
```

**Cause:** `%sql SHOW DATABASES;` was run before any connection existed. The `%sql` command needs a connection first.

**Fix:** run the connection cell first, ending with `%sql engine`, then run the `%sql` cell.

**Lesson:** order matters in a notebook. Connect, then query. The connection is lost on every kernel restart, so run the connection cell again after restarting.

---

## Problem 4: `use arunachalam` gave `SyntaxError`

**Symptom**

```
use arunachalam
    ^
SyntaxError: invalid syntax
```

**Cause:** a plain cell is Python. `use arunachalam` is SQL, so Python rejected it.

**Fix (any one):**

```python
%sql USE arunachalam;
```

```python
pd.read_sql("SELECT * FROM arunachalam.your_table LIMIT 5", engine)
```

**Lesson:** SQL needs `%sql`, `%%sql`, or `pd.read_sql(...)` to run in a notebook. Writing `database.table` avoids relying on `USE`, because the database selection may not persist between queries.

---

## Problem 5: Automatic `%%sql` startup script

**What was tried:** a small script in `~/.ipython/profile_default/startup/` that added `%%sql` automatically to any cell starting with an SQL word (`select`, `show`, `use`, and so on), so plain `show databases;` would work.

**Result:** it was removed later, to return to a regular Jupyter. The script and the `extensions = ['sql']` line were deleted.

**Lesson:** this is a convenience hack. It only works for cells that start with a known SQL keyword, and it changes how every cell behaves. For beginners, explicit `%sql` or `pd.read_sql` is clearer.

---

## Problem 6: `Line magic function %sql not found`

**Symptom**

```
UsageError: Line magic function `%sql` not found.
UsageError: Cell magic `%%sql` not found.
```

**Possible causes found while investigating:**

| Cause | How to tell |
|---|---|
| The setup was removed, so nothing loads `sql` | The error appears right after cleanup |
| `jupysql` is not installed in the notebook's environment | `%load_ext sql` gives `ModuleNotFoundError` |
| `pip install` ran in a PowerShell tab without `(venv)` | Prompt shows no `(venv)`; package went to the global Python |
| The kernel was not restarted after changing settings | Settings load only at kernel start |

**Fix, in order:**

1. Install from inside the notebook, so it lands in the correct environment:

```python
%pip install jupysql pymysql
```

2. Restart: **Kernel**, then **Restart Kernel**.
3. Load the extension by hand to see any real error:

```python
%load_ext sql
```

4. Connect and test:

```python
%sql engine
%sql SHOW DATABASES;
```

**Lesson:** the notebook has its own Python. Check which one with:

```python
import sys
print(sys.executable)
%pip show jupysql
```

---

## Problem 7: `pip` installed into the wrong Python

**Symptom:** `pip install jupysql pymysql` reported success, but the notebook still could not find `jupysql`. The prompt read `PS C:\windows\system32>` with no `(venv)`.

**Cause:** with no `(venv)` active, `pip` installs into the global Python. The notebook runs from the venv, so it cannot see that install.

**Fix:** either activate the venv before `pip`, or use `%pip` inside the notebook.

```powershell
cd $HOME\jupyter-work
.\venv\Scripts\Activate.ps1
pip install jupysql pymysql
```

**Lesson:** always check the prompt for `(venv)` before running `pip`.

---

## Problem 8: Closing Jupyter correctly

**Symptom:** unsure how to close the notebook; closing the browser tab left Jupyter running.

**Cause:** the notebook kernel and the server are separate processes. Closing the tab stops neither.

**Fix:**
1. **File**, then **Shut Down Notebook** (stops the kernel).
2. In the server PowerShell tab, press **Ctrl + C** (and `y` if asked).
3. Run `deactivate` to leave the venv.

---

## Troubleshooting method summary

| Step | Habit |
|---|---|
| 1 | Read the **last line** of the error first; it names the problem |
| 2 | Check **where** you are: notebook vs PowerShell, `(venv)` on or off |
| 3 | Change **one thing** at a time, then test |
| 4 | Test small: `%load_ext sql` alone before a full query |
| 5 | Check the environment: `sys.executable`, `%pip show` |
| 6 | Restart the kernel after changing settings or packages |
| 7 | Keep secrets out of notebooks: use `getpass` |
