# 🌸 DayBloom
### A cozy productivity workspace for your everyday plans

[**Try the live app**](https://productivity-app-zeta-gilt.vercel.app/) · **Status:** Public beta · **Source code:** Private

DayBloom is a full-stack productivity web application that brings tasks, recurring schedules, notes, a calendar, and progress tracking into one organized workspace. It features a pastel, glassmorphism-inspired interface and supports separate, private accounts for each user.

> **Portfolio showcase:** This repository documents the project and links to the live application. The full application source code is kept in a separate private repository.

## ✨ What you can do

| Feature | Description |
| --- | --- |
| **Task management** | Create, organize, complete, and manage tasks across daily, weekly, monthly, and yearly periods. |
| **Recurring schedules** | Set up repeating tasks, manage occurrences, and keep previous completion history. |
| **Calendar** | View scheduled activities and track completed tasks by date. |
| **Notes** | Write, edit, pin, and organize notes. |
| **Progress tracking** | Review task completion, streaks, and productivity trends. |
| **Trash & restore** | Recover supported deleted items without immediately losing history. |
| **Personal accounts** | Sign up, sign in, manage a profile image, and keep each user's content separate. |
| **Responsive UI** | Use the app from desktop and mobile browsers. |

## 📸 Screenshots

Real application screenshots are being prepared. This section will show the **Dashboard**, **Tasks**, **Calendar**, **Notes**, and **My Progress** pages, with a mobile preview.

## 🛠️ Technology

| Layer | Tools |
| --- | --- |
| **Backend** | Python, Flask, Flask-SQLAlchemy |
| **Frontend** | HTML, CSS, JavaScript |
| **Database** | PostgreSQL on Supabase (migrated from SQLite) |
| **Profile image storage** | Supabase Storage (private bucket) |
| **Hosting** | Vercel |
| **Version control** | Git and GitHub |

## 🧩 Implementation highlights

- Migrated existing application records from local SQLite to cloud-hosted PostgreSQL without discarding the original backup.
- Implemented user account authentication and server-side ownership checks for private task, note, and history data.
- Added recurring tasks, activity history, and progress reporting across time periods.
- Moved profile images to private cloud storage while retaining account-scoped access.
- Improved live-app responsiveness by deploying the Flask function closer to the database region.
- Used automated tests for important workflows and UI behavior.

## 🚀 Live beta

**[Open DayBloom](https://productivity-app-zeta-gilt.vercel.app/)**

DayBloom is currently available for small-group testing. You can create an account and explore the app. As with any beta project, avoid storing highly sensitive information while testing.

## 🔐 About the source code

The production code, database credentials, and user data are **not** included in this public portfolio repository. Source access can be discussed privately when appropriate.

---

*Made to make everyday progress feel a little lighter.* 🌸
