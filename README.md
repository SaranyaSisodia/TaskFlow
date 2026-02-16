# TaskFlow — Frontend Internship Assignment

A fully functional **Task Board** app with static login, drag & drop, filtering, activity logging, and localStorage persistence — built as a **zero-dependency single HTML file** (pure vanilla JS + CSS, no frameworks, no build step).

---

## 🚀 Live Demo

> **URL:** https://saranyasisodia.github.io/TaskFlow/  
> **Repo:** https://github.com/SaranyaSisodia/TaskFlow  
> **Credentials:** `intern@demo.com` / `intern123`

---

## 📋 Features Implemented

### ✅ Static Login Flow
- Login page with hardcoded credentials (`intern@demo.com` / `intern123`)
- Proper error messages for empty fields and invalid credentials
- **Remember me** — persists email to `localStorage` across sessions
- Session persistence — stay logged in after page refresh
- Logout with confirmation dialog
- Board is fully protected — inaccessible without login

### ✅ Task Board
- **Three fixed columns:** Todo, Doing, Done
- **Full task model:** Title (required), Description, Priority, Due Date, Tags, CreatedAt
- **Create / Edit / Delete** tasks via modal forms with validation
- **Drag & Drop** across columns using native HTML5 Drag API
- **Search** — real-time filter by task title
- **Filter** — by priority (All / High / Medium / Low)
- **Sort** — by due date ascending, empty dates sorted last

### ✅ Persistence & Reliability
- Board state auto-saves to `localStorage` on every change
- Survives page refresh, tab close, and browser restart
- Safe handling of missing or corrupt storage data
- **Reset Board** — restores sample tasks with a confirmation dialog

### ✅ Activity Log
- Sidebar tracking the 50 most recent actions:
  - ✨ Task created
  - 📝 Task edited
  - ↔️ Task moved between columns
  - 🗑️ Task deleted
- Timestamps on every entry
- Clearable log

---

## 🛠 Tech Stack

| Concern | Choice | Reason |
|---|---|---|
| Language | Vanilla JavaScript (ES6+) | Zero dependencies, works offline |
| Styling | Pure CSS with custom properties | Full control, no build step |
| State | Plain JS variables + localStorage sync | Simple and reliable |
| Persistence | `localStorage` | No backend required |
| Fonts | Google Fonts (loads if online, falls back gracefully) | Distinctive aesthetic |
| Drag & Drop | Native HTML5 Drag API | No libraries needed |
| Build | Single `index.html` file | Double-click to run anywhere |

---

## 📁 Project Structure

```
Hintro Assignment/
├── index.html    ← The entire application (HTML + CSS + JS)
└── README.md     ← This file
```

Inside `index.html`:

```
index.html
├── <style>        CSS variables, layout, all component styles
└── <script>       Vanilla JS application
    ├── Constants & state  (CREDS, COLS, tasks, log arrays)
    ├── Storage helpers    (S.get / S.set / S.del)
    ├── Login logic        (doLogin, doLogout, remember me)
    ├── Board rendering    (renderBoard, renderCard, renderStats)
    ├── Drag & Drop        (onDragOver, onDragLeave, onDrop)
    ├── Tag input          (initTags, addTag, removeTag, renderTags)
    ├── Task modal         (openCreateModal, openEditModal, submitTask)
    ├── Confirm modal      (openConfirm, execConfirm)
    ├── Activity log       (addLog, renderLog, clearLog)
    ├── Toast notifications
    └── Boot function      (auto-restores session on load)
```

---

## ⚙️ Setup & Running Locally

### Option 1 — Just double-click (simplest)
No install, no server, no extensions needed:
```
Double-click index.html → opens in your browser → done ✅
```

### Option 2 — VS Code Live Server
1. Install the **Live Server** extension in VS Code (by Ritwick Dey)
2. Right-click `index.html` → **Open with Live Server**
3. Visit `http://127.0.0.1:5500`

### Option 3 — Python local server
```bash
python3 -m http.server 8080
# Visit http://localhost:8080
```

---

## 🌐 Deployment (GitHub Pages)

This project is deployed at: **https://saranyasisodia.github.io/TaskFlow/**

To redeploy or update:
1. Make your changes to `index.html` or `README.md`
2. Run in terminal:
   ```bash
   git add .
   git commit -m "Update: describe your changes"
   git push
   ```
3. GitHub Pages auto-rebuilds within 1-2 minutes

---

## 🧪 Tests

Three tests verifiable manually:

**Test 1 — Login validation**
- Submit with empty fields → error banner appears
- Submit with wrong credentials → "Invalid email or password"
- Correct credentials → redirected to board ✅

**Test 2 — Task creation validation**
- Open New Task modal → click Save with empty title → inline error appears
- Fill title → task card appears in the correct column ✅

**Test 3 — Persistence across refresh**
- Create a task → refresh the page → task still there ✅
- Log in with "Remember me" checked → close tab → reopen → email pre-filled ✅

---

## 🎨 Design Decisions

- **Dark theme** — readable, modern, developer-friendly aesthetic
- **Color-coded priority** — left border bar on each card (red / amber / green)
- **Due date warnings** — turns amber if due within 2 days, red if overdue
- **Activity log sidebar** — real-time feedback on every action taken
- **Animated modals & cards** — smooth cubic-bezier transitions
- **Toast notifications** — bottom-right confirmations for every action
- **Empty states** — friendly messages when columns are empty or filtered

---

## 📝 State Management Approach

All state lives in plain JavaScript variables that are synced to `localStorage` on every change:

- `tasks` — array of task objects, source of truth for the board
- `log` — array of activity entries, capped at 50
- `sortOn` — boolean for due-date sort toggle
- `dragId` — tracks which card is being dragged
- `currentTags` — live tag array for the modal tag input
- `confirmCb` — stores the callback for the confirm dialog

Every mutation calls `saveTasks()` or `saveLog()` which writes to `localStorage`, so data is never lost on refresh.

---

## 👤 Author

**Saranya Sisodia**  
GitHub: [@SaranyaSisodia](https://github.com/SaranyaSisodia)

Submitted for the **Hintro Frontend Internship Assignment**