# 🧩 Task Board – Vibe Coding Assignment

A clean, minimal **full-stack Task Board application** built as part of a **60-minute Vibe Coding Assignment** to demonstrate Python backend structure, API design, frontend–backend integration, and UI polish.

---

## 🚀 Live Demo

🔗 **Replit Preview:** https://replit.com/join/woawnzmcvz-vkhizar

---

## 🎯 Assignment Objective

Build a small, working full-stack application that demonstrates:
- Clean, structured **Python backend code**
- Well-designed **REST APIs**
- Smooth **frontend + backend integration**
- Visually clean and usable UI
- Good engineering judgement under time constraints

---

## 🛠 Tech Stack

### Backend
- **Python**
- **FastAPI**
- **Pydantic**
- **Uvicorn**

### Frontend
- **React (Vite)**
- **Tailwind CSS**
- Native `fetch` API

### Storage
- **In-memory runtime storage** (no external database)

---

## ✨ Features

### Core Features
- ➕ Add tasks
- 📋 View all tasks
- ✅ Mark tasks as complete / incomplete
- 🗑️ Delete tasks
- 📊 Progress indicator (percentage + progress bar)

### ⭐ Unique Feature – Smart Focus Mode
- Automatically highlights the **next incomplete task**
- Encourages focus and task completion
- Lightweight UX enhancement without over-engineering

---

## 🧠 API Design

| Method | Endpoint | Description |
|------|---------|------------|
| POST | `/tasks` | Create a new task |
| GET | `/tasks` | Fetch all tasks |
| PUT | `/tasks/{id}` | Toggle task completion |
| DELETE | `/tasks/{id}` | Delete a task |

APIs are intentionally minimal and RESTful to keep the frontend simple and readable.

---


