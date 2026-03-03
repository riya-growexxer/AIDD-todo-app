# Push todo-app to GitHub

Your local repo is ready: **main** branch with commit **"initial commit"** (109 files).  
Remote is set to: `https://github.com/riya-growexxer/AIDD-todo-app.git`

## 1. Create the repository on GitHub

1. Open: **https://github.com/new?name=AIDD-todo-app**
2. Repository name: **AIDD-todo-app**
3. Leave **empty** (do not add README, .gitignore, or license).
4. Click **Create repository**.

## 2. Push from your machine

From the project root (where you have Git and GitHub auth configured):

```bash
cd /home/riya/AIDD1/todo-app
git push -u origin main
```

## 3. Create the production branch

After the push succeeds, create **production** from **main** (e.g. on GitHub: Branch → New branch `production` from `main`, or run locally):

```bash
git branch production main
git push -u origin production
```

Or create the branch on GitHub: **Code** → branch dropdown → **New branch** → name: `production`, create from: `main`.

---

- **README.md** is already at the project root.
- **production** should be created from **main** after the initial push.
