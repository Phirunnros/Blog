# Blog
This is blog the lesson with html to practice for the frontend jot acheivment for my porfolio too.


Absolutely 😄💻
Here is the FULL real workflow developers use to push code to [GitHub](https://github.com?utm_source=chatgpt.com) from the beginning.

---

# 🧠 BEFORE STARTING

You need:

✅ Git installed
✅ GitHub account
✅ A project folder with files

Example folder:

```text id="7fqgqo"
Blog
 ├── index.html
 ├── style.css
 └── script.js
```

---

# 🚀 FULL PROCESS TO PUSH CODE TO GITHUB

---

# STEP 1 — Create Repository on GitHub

Go to:

[GitHub New Repository Page](https://github.com/new?utm_source=chatgpt.com)

Create:

* Repository name: `Blog`
* Public or Private
* Click **Create repository**

---

# STEP 2 — Open Git Bash

Go into your project folder.

Example:

```text id="94q6u5"
D:\User\Blog
```

Right click inside folder →

```text id="1u2zmg"
Open Git Bash Here
```

---

# STEP 3 — Check Files (Optional)

```bash id="e0c7qk"
ls
```

Purpose:

👉 Show files inside folder

Example result:

```text id="xikj7p"
index.html
style.css
script.js
```

---

# STEP 4 — Start Git

```bash id="d2iqv2"
git init
```

Purpose:

👉 Turn folder into Git project

You only do this ONCE.

---

# STEP 5 — Add Files

```bash id="w7m7l9"
git add .
```

Purpose:

👉 Select all files for commit

`.` means “everything”

---

# STEP 6 — Commit Files

```bash id="u6sq8j"
git commit -m "first commit"
```

Purpose:

👉 Save current version of project

---

# STEP 7 — Connect GitHub Repository

Copy repository URL.

Example:

```text id="e5g2md"
https://github.com/Phirunnros/Blog.git
```

Then:

```bash id="e0it1w"
git remote add origin https://github.com/Phirunnros/Blog.git
```

Purpose:

👉 Connect local project to GitHub

⚠️ Only once.

---

# STEP 8 — Push Code

```bash id="wl2f4q"
git branch -M main
git push -u origin main
```

Purpose:

👉 Upload code to GitHub

---

# 🎉 DONE

Refresh your GitHub repository page.

You should now see:

```text id="6q2ubn"
index.html
style.css
script.js
```

---

# 🔄 AFTER EDITING CODE LATER

Suppose you change your HTML or CSS.

You DO NOT repeat all commands again.

Only use:

```bash id="l97h24"
git add .
git commit -m "update website"
git push
```

---

# 📘 WHAT EACH COMMAND MEANS

| Command                 | Meaning               |
| ----------------------- | --------------------- |
| `ls`                    | show files            |
| `git init`              | start Git             |
| `git add .`             | prepare files         |
| `git commit`            | save snapshot         |
| `git remote add origin` | connect GitHub        |
| `git push`              | upload code           |
| `git branch -M main`    | rename branch to main |

---

# ⚠️ COMMON ERRORS

## Error:

```bash id="u9jw76"
remote origin already exists
```

Fix:

👉 Repository already connected.

Just use:

```bash id="5lfj3q"
git push
```

---

## Error:

```bash id="vuk5eg"
nothing to commit
```

Meaning:

👉 No new changes were made.

---

## Error:

```bash id="g8f5iq"
failed to push some refs
```

Fix:

```bash id="pxn7vt"
git pull origin main --allow-unrelated-histories
git push
```

---

# 🧠 REAL DEVELOPER WORKFLOW

```bash id="0hnf7s"
git add .
git commit -m "describe changes"
git push
```

Developers use these commands almost every day 🚀

