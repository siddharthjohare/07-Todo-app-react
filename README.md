# 📝 React Todo App

A responsive Todo application built with **React.js** and **Vite**. Instead of React Router, it switches smoothly between a **Form view** and a **List view** using React state. It supports adding, editing, deleting, completing tasks, **All / Active / Completed** filters, and `localStorage` persistence.

---

## 🚀 Live Demo
👉 **[View Live Todo App](https://07-todo-app-react.vercel.app/)**

---

## ✨ Features
- **Full CRUD Operations:** Add new tasks, edit existing tasks, and delete individual tasks.
- **State-Based View Switching:** Navigates between the **Form view** and **List view** using React state (without React Router).
- **Task Completion & Filters:** Mark tasks as completed, clear completed tasks, and filter by **All**, **Active**, or **Completed**.
- **Persistent Storage:** Automatically saves and loads tasks from browser `localStorage` (`react_todos`).
- **Responsive UI:** Styled with CSS3 variables, smooth transitions, and keyframe animations.

---

## 🔄 How it Works
1. **State & Persistence:** On initial load, `useState` reads saved tasks from `localStorage`, and `useEffect` keeps storage synced whenever tasks are added, updated, or deleted.
2. **View Switching:** Clicking navigation links updates a `view` state string (`"form"` or `"list"`) to conditionally render `TodoForm` or `TodoList`.
3. **Add / Edit / Filter:** `TodoForm` handles both creating (`Date.now()` ID) and editing tasks, while `TodoList` filters tasks dynamically by **All / Active / Completed**.

---

## 📦 Tech Stack
- **Frontend:** React.js (Functional Components & Hooks: `useState`, `useEffect`)
- **Build Tool:** Vite
- **Styling:** Modern CSS3 (Variables, Transitions, Keyframe Animations)
- **Storage:** Browser `localStorage`

---

## 📂 Project Structure
```text
src/
├── components/
│   ├── Navigation.jsx   # Switches active view between Form and List
│   ├── TodoForm.jsx     # Shared form for adding and editing tasks
│   └── TodoList.jsx     # Displays tasks with filters, complete, edit, and delete actions
├── App.jsx              # Main state management, view switching, and LocalStorage sync
└── App.css              # Layout, CSS variables, transitions, and responsive styles
```

---

## 🖥️ Run Locally
```bash
git clone https://github.com/siddharthjohare/07-Todo-app-react.git
cd 07-Todo-app-react
npm install
npm run dev
```

---

## 🔧 Future Improvements
- Replace state-based view switching with React Router (`/`, `/list`, `/edit/:id`)
- Add a "Pending: N" task counter
- Add a screenshot or short demo GIF
