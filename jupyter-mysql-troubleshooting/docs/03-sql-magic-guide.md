# 03. SQL Magic Commands (`%sql` and `%%sql`)

Magic commands are shortcuts that start with `%` and only work in Jupyter. SQL magic comes from the `jupysql` package.

## Install and load

Inside the notebook:

```python
%pip install jupysql pymysql
```

Restart the kernel, then:

```python
%load_ext sql
```

## Connect once per notebook

```python
from getpass import getpass
from sqlalchemy import create_engine
from sqlalchemy.engine import URL

password = getpass("MySQL root password: ")
engine = create_engine(URL.create(
    "mysql+pymysql", username="root", password=password,
    host="127.0.0.1", port=3306,
))
%sql engine
```

## Run queries

| Style | Example | Use for |
|---|---|---|
| Line magic (one `%`) | `%sql SHOW DATABASES;` | One-line queries |
| Cell magic (two `%%`) | `%%sql` on its own first line, query below | Multi-line queries |
| pandas | `pd.read_sql("...", engine)` | Results as a DataFrame for analysis |

Cell magic example. `%%sql` must be **alone on the first line**:

```sql
%%sql
SELECT * FROM sakila.actor
LIMIT 5;
```

## Load `%sql` automatically (optional)

In a PowerShell tab with `(venv)` active:

```powershell
ipython profile create
Add-Content "$HOME\.ipython\profile_default\ipython_config.py" "c.InteractiveShellApp.extensions = ['sql']"
```

Run `Add-Content` only once, or the line is duplicated. Restart the kernel afterwards. If automatic loading is unreliable, put `%load_ext sql` at the top of the connection cell instead. It always works.

## What cannot be automatic

`%%sql` is how Jupyter knows a cell is SQL and not Python, so it normally has to be typed. A startup script can add it for cells that begin with an SQL keyword, but this was removed from this project to keep Jupyter regular (see Problem 5).

## Remember

- The connection is not saved. Run the connection cell first after every kernel restart.
- The password is requested each time, on purpose.
- Use `database.table` in queries so `USE` is not needed.
