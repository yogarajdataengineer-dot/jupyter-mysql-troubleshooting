# 05. Upload This Project to GitHub

Two ways: **Option A** uses the GitHub website (no installs). **Option B** uses Git commands.

First, extract the zip (right-click, **Extract All**) so you have a normal folder.

---

## Option A: Upload through the GitHub website

1. Sign in at github.com. Click **+**, then **New repository**.
2. Name it `jupyter-mysql-troubleshooting`. Choose **Public**. Do **not** tick "Add a README" (this project already has one). Click **Create repository**.
3. On the empty repo page, click **uploading an existing file**.
4. Open the extracted folder. Select everything inside it (`README.md`, `docs`, `notebooks`, `requirements.txt`, `.gitignore`) and drag it into the browser. Dragging the folders keeps the structure.
5. Type a message such as `Add Jupyter MySQL troubleshooting project`.
6. Click **Commit changes**.

If `.gitignore` did not drag in (hidden files sometimes do not), click **Add file**, then **Create new file**, name it `.gitignore`, paste its contents, and commit.

---

## Option B: Upload with Git commands

### One-time setup

Install Git for Windows from git-scm.com, then open a new PowerShell and tell Git who you are:

```powershell
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

### Create the empty repo on GitHub

Do steps 1 and 2 of Option A (create the repo, no README). Copy its URL, for example `https://github.com/YOUR-USERNAME/jupyter-mysql-troubleshooting.git`.

### Push the project

In PowerShell, go into the extracted folder and run one command at a time:

```powershell
cd path\to\jupyter-mysql-troubleshooting
```

```powershell
git init
```

```powershell
git add .
```

```powershell
git commit -m "Add Jupyter MySQL troubleshooting project"
```

```powershell
git branch -M main
```

```powershell
git remote add origin https://github.com/YOUR-USERNAME/jupyter-mysql-troubleshooting.git
```

```powershell
git push -u origin main
```

A browser window may open the first time to sign in to GitHub. Approve it, and the push continues.

### Update later

After editing files:

```powershell
git add .
git commit -m "Update docs"
git push
```

---

## Before you make it public

- No passwords, tokens, or the `?token=...` Jupyter URL anywhere in the files.
- The notebook has no saved outputs (Kernel, then Restart and Clear Outputs).
- The `venv` folder is ignored by `.gitignore` and must never be uploaded.
- Pin the repository on your GitHub profile and add the link to your resume.

## Common Git errors

| Error | Fix |
|---|---|
| `git is not recognized` | Install Git for Windows, then open a new PowerShell |
| `remote origin already exists` | `git remote set-url origin <url>` |
| `failed to push ... non-fast-forward` | The repo already has files. Run `git pull origin main --allow-unrelated-histories`, then push again |
| `Author identity unknown` | Run the two `git config` commands above |
