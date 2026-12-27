[repository_readme.md](https://github.com/user-attachments/files/36882215/repository_readme.md)
# Daily Expense Report 26-27

A mobile-first, single-file expense intake, payee ledger, and Tally-friendly export app (`index.html`) with optional Google Workspace Drive backup/sync.

## Features
- **Quick Intake & Date Controls:** One-tap `‹`, `Today`, `Yesterday`, and `›` date navigation, live math expressions (`+ - * /`), and split multi-line entries.
- **Workbook Groups & Built-in Payees:** Preloaded workbook groups and your `BUILTIN_PAYEES` list, plus custom groups and payee CRUD with opening balances.
- **Separate OWED & PAID Exports:** Individual payee exports in **Excel (.xls)** (separate `OWED` and `PAID` worksheets) and **PDF** (two-table print/preview report).
- **Google Workspace Drive Sync:** Optional OAuth token client sync (`drive.file` scope) to push/pull JSON backups.

## Quick Start for Git
1. Place `index.html` and `README.md` in your repository root.
2. Add a `.gitignore` (for example, ignoring editor/OS temp files like `.DS_Store`).
3. Commit and push:
   ```bash
   git add index.html README.md
   git commit -m "Add Daily Expense Report 26-27 app"
   git push -u origin main
   ```

## Google Drive Sync Notes
- Enable the **Google Drive API** in Google Cloud Console.
- Create an **OAuth 2.0 Client ID** (Web application) and add your hosted origin (or `http://localhost:...`) to **Authorized JavaScript origins**.
