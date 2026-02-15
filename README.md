# Gesturix — Sign Language Learning System

---

## What the System Is For

**Gesturix** is a **sign language learning platform** for:

- **Students** — e.g. those taking a course and tracking progress by name, course, and year.
- **Self-learners** — anyone who wants to study **American Sign Language (ASL)** or **Filipino Sign Language (FSL)** at their own pace.
- **Educators** — a simple, browser-based tool to support sign language instruction (no server required).

The system teaches vocabulary through **interactive lessons** (alphabet, numbers, greetings, common words), **quizzes**, and a **rhythm game**, while keeping progress and achievements **per user** in the browser.

---

## System Objectives

| Objective | Description |
|-----------|-------------|
| **Teach sign language** | Deliver structured ASL and FSL content (alphabet, numbers, greetings, common words) with clear visuals and descriptions. |
| **Reinforce learning** | Provide quiz mode and a rhythm game so users practice recognition and recall. |
| **Track progress** | Store signs learned, quiz scores, and quizzes completed; show overall and per-category progress. |
| **Motivate learners** | Use achievements and visible stats to encourage continued use. |
| **Support multiple users** | Allow sign-up and login so each user has their own profile and progress (stored locally). |
| **Work offline-capable** | Run entirely in the browser with no backend; data stays in localStorage and IndexedDB. |

---

## System Mechanics

- **Access** — User opens the app → lands on **Gesturix** landing page → **Get started** → **Sign up** or **Login** → enters main app (**Home**).
- **Learning** — User picks a **language** (ASL or FSL) and a **category** (Alphabet, Numbers, Greetings, Common words) → browses **flashcard-style lessons** (sign visual, name, description) → can **Take quiz** for that category.
- **Practice** — From **Practice**, user can start a **quiz** (multiple-choice by category) or the **rhythm game** (falling sign: choose correct option before it hits the line; score and combo).
- **Progress** — **Home** shows summary stats (signs learned, total score, quizzes completed). **Progress** section shows overall percentage, achievements, and progress by category; user can **reset all progress** if needed.
- **Data** — Accounts and session in **localStorage**; detailed stats (and achievements) in **IndexedDB** with auto-save and save on logout.

---

## Other Key Info

| Item | Detail |
|------|--------|
| **Type** | Static web app (HTML, CSS, JavaScript); no backend or build step. |
| **Entry point** | `index.html` (landing); after login, `home.html` (main app). |
| **Languages taught** | American Sign Language (ASL), Filipino Sign Language (FSL). |
| **Storage** | localStorage (users, session, progress snapshot); IndexedDB (stats, achievements). |
| **Security** | Passwords hashed client-side only; suitable for local/educational use, not production. |

---

## Table of Contents

- [Gesturix — Sign Language Learning System](#gesturix--sign-language-learning-system)
  - [What the System Is For](#what-the-system-is-for)
  - [System Objectives](#system-objectives)
  - [System Mechanics](#system-mechanics)
  - [Other Key Info](#other-key-info)
  - [Table of Contents](#table-of-contents)
  - [Project Overview](#project-overview)
  - [Features](#features)
    - [Authentication \& Profile](#authentication--profile)
    - [Learning Content](#learning-content)
    - [Practice](#practice)
    - [Progress \& Achievements](#progress--achievements)
  - [Programming Stack](#programming-stack)
    - [Frontend](#frontend)
    - [Styling \& Assets](#styling--assets)
    - [Data \& Storage](#data--storage)
    - [Deployment \& Runtime](#deployment--runtime)
  - [Project Structure](#project-structure)
    - [File Roles](#file-roles)
  - [System Architecture](#system-architecture)
  - [Getting Started](#getting-started)
    - [Prerequisites](#prerequisites)
    - [Run Locally](#run-locally)
  - [User Flow](#user-flow)
  - [Data \& Storage](#data--storage-1)
    - [localStorage](#localstorage)
    - [IndexedDB (stats.js)](#indexeddb-statsjs)
    - [Security Note](#security-note)
  - [Customization \& Theming](#customization--theming)
  - [Browser Support](#browser-support)
  - [Summary](#summary)

---

## Project Overview

**Gesturix** is a client-side sign language learning platform. Users can register, log in, and access:

- **Lessons** — Alphabet, numbers, greetings, and common words for ASL and FSL
- **Practice** — Quiz mode and a rhythm-based game to reinforce learning
- **Progress** — Stats, achievements, and per-category progress with optional reset

All user data (accounts, progress, stats) is stored in the browser using **localStorage** and **IndexedDB**; no backend server is required.

---

## Features

### Authentication & Profile

- **Landing page** — Introduction and “Get started” entry point
- **Sign up** — Name, course, year, and password (stored client-side)
- **Login** — Session stored in `localStorage`; redirect to home when already logged in
- **Logout** — Clears session and saves progress before redirecting to landing

### Learning Content

- **Language toggle** — Switch between ASL (American) and FSL (Filipino)
- **Lesson categories**
  - **Alphabet** — A–Z (ASL/FSL)
  - **Numbers** — 0–10
  - **Greetings** — Hello, goodbye, please, thank you, etc.
  - **Common words** — Eat, drink, home, family, love, etc.
- **Flashcard-style lessons** — Sign visual (emoji), name, and description with previous/next navigation
- **Per-category progress bars** — Visual progress within each category

### Practice

- **Quiz mode** — Multiple-choice quiz from selected lesson category; score and total questions displayed; results screen with score, percentage, and retry/back options
- **Rhythm game** — Falling-sign game: user selects the correct sign before it reaches the line; score and combo tracking; category selectable (alphabet, numbers, greetings, common words)

### Progress & Achievements

- **Home stats** — Signs learned, total score, quizzes completed
- **Progress section** — Overall progress circle, achievements list, progress by category
- **Achievements** — Unlocked based on score and activity (handled in app logic)
- **Reset progress** — Optional full reset of user progress and stats

---

## Programming Stack

### Frontend

| Technology        | Purpose |
|-------------------|--------|
| **HTML5**         | Structure and semantics for all pages |
| **CSS3**          | Layout, typography, and custom styles |
| **Tailwind CSS**  | Utility-first styling via CDN; custom theme (primary/accent colors, Inter font) |
| **Vanilla JavaScript (ES6+)** | App logic, navigation, quizzes, games, and data handling |

### Styling & Assets

| Resource           | Usage |
|--------------------|--------|
| **Tailwind CSS**   | `https://cdn.tailwindcss.com` — configured with custom `theme.extend` (fonts, colors) |
| **Bootstrap Icons**| `home.html` — icons in main app (house, book, controller, chart, etc.) |
| **Lucide Icons**   | `index.html`, `login.html`, `signup.html` — landing and auth pages |
| **Google Fonts — Inter** | Primary font (weights 300–700) |
| **styles.css**     | Global and component-specific overrides, layout helpers |
| **animations.css** | Keyframe animations (e.g. `heroFadeIn`, `slideUp`, `fade-in`) |

### Data & Storage

| Technology   | Purpose |
|-------------|--------|
| **localStorage** | User list (`signLanguageUsers`), current session (`currentUser`), lesson progress (`signLanguageProgress`) |
| **IndexedDB**    | Persistent user stats (e.g. `GesturixDB` / `userStats`) via `stats.js` — scores, achievements, auto-save |

### Deployment & Runtime

- **Static hosting** — No build step; open `index.html` or serve the folder with any static server
- **No backend** — No server-side language or database; runs entirely in the browser

---

## Project Structure

```
Sign System/
├── index.html        # Landing page — “Gesturix” hero, Get started
├── login.html        # Login form (name, password)
├── signup.html       # Registration (name, course, year, password)
├── home.html         # Main app — nav (Home, Lessons, Practice, Progress), all sections
├── styles.css        # Global and component CSS
├── animations.css    # Keyframe animations
├── script.js         # Core logic: users, auth, lessons, quiz, rhythm game, progress
├── stats.js          # IndexedDB wrapper: init, save/load/delete stats, auto-save
├── darkmode.js       # Theme toggler (dark/light) with localStorage support
└── README.md         # This documentation
```

### File Roles

- **index.html** — Entry point; redirects to `home.html` if user is logged in.
- **login.html / signup.html** — Auth UI; read/write users and session via `script.js`.
- **home.html** — SPA-like experience with sections (home, lessons, practice, progress); includes `stats.js` and `script.js`, and overrides for IndexedDB-backed save/reset.
- **script.js** — User CRUD, hashed passwords, progress, ASL/FSL sign data, navigation, quiz and rhythm game logic.
- **darkmode.js** — Handles dark/light mode toggle; persists preference in localStorage and updates page theme.
- **stats.js** — IndexedDB init, save/load/reset stats, and optional auto-save timer.

---

## System Architecture

- **Presentation** — HTML pages with Tailwind and custom CSS; Bootstrap Icons (home) and Lucide (landing, auth).
- **Application logic** — `script.js`: routing by section, lesson rendering, quiz flow, rhythm game loop, progress and achievement updates.
- **Data layer** — `localStorage` for users and session; `stats.js` for IndexedDB (stats and achievements). `home.html` wires `saveProgress`, `saveUserProgress`, `updateQuizStats`, and `markSignLearned` to also persist via IndexedDB.
- **Flow** — User lands on `index.html` → Login/Sign up → `home.html` → navigate between Home, Lessons, Practice, Progress. All state is client-side.

---

## Getting Started

### Prerequisites

- A modern browser (Chrome, Firefox, Edge, Safari) with JavaScript and localStorage/IndexedDB enabled.
- No Node.js or package manager required for basic use.

### Run Locally

1. **Option A — File**
   - Open `index.html` in the browser (e.g. double-click or “Open with” browser).
   - Note: Some features may be limited under `file://` (e.g. strict CORS); prefer Option B for full behavior.

2. **Option B — Local server**
   - From the project folder run a static server, for example:
     - **Node:** `npx serve .` or `npx http-server .`
     - **Python 3:** `python -m http.server 8000`
   - Open `http://localhost:8000` (or the port shown).

3. **First use**
   - Click “Get started” → Sign up (name, course, year, password) → Log in → You are on the Home dashboard.

---

## User Flow

1. **Landing (`index.html`)** — User clicks “Get started” (or is redirected to home if already logged in).
2. **Auth** — Sign up or log in; session stored in `localStorage`.
3. **Home (`home.html`)** — Welcome message, stats (signs learned, total score, quizzes), “Start learning”.
4. **Lessons** — Pick category (Alphabet, Numbers, Greetings, Common words) → view flashcards → “Take quiz” to start quiz from that content.
5. **Practice** — “Start quiz” (uses lesson context) or “Play game” for rhythm game; choose category for rhythm game.
6. **Progress** — View overall progress, achievements, and progress by category; optional “Reset all progress”.
7. **Logout** — Confirmation, save stats (including IndexedDB), clear session, redirect to `index.html`.

---

## Data & Storage

### localStorage

- **`signLanguageUsers`** — Array of user objects: `name`, `course`, `year`, hashed `password`, `progress`, `lastLogin`.
- **`currentUser`** — JSON of logged-in user (name, course, year).
- **`signLanguageProgress`** — Current user’s progress (per language/category, scores, achievements).

### IndexedDB (stats.js)

- **Database:** `GesturixDB`; **store:** `userStats`.
- **Records:** `userId`, `userName`, `stats`, `lastUpdated`.
- Used to persist stats (and achievements) across sessions; auto-save and save on logout/before unload are used where applicable.

### Security Note

Passwords are hashed client-side (simple hash in `script.js`). This is **not** secure for production; the app is intended for local or educational use. For real deployments, use a proper backend with secure authentication.

---

## Customization & Theming

- **Tailwind theme** — In each HTML file, the `<script>` block configures `tailwind.config` with:
  - **Font:** `Inter` (Google Fonts).
  - **Colors:** `primary` (sky blue shades) and `accent` (violet); used for buttons, links, progress.
- **Dark theme** — Background `#0a0a0a`, cards `#171717`, borders `#262626`; text `#e5e5e5` / `#a3a3a3`.
- **styles.css** — Override or extend any layout/component; scrollbar hiding and global resets are defined here.
- **animations.css** — Adjust or add keyframes for hero, modals, and transitions.

- **Dark/light mode toggle** — `darkmode.js` handles theme switching. A button with `id="darkModeToggle"` toggles between themes, storing the user’s preference in `localStorage` and updating a `data-theme` attribute on the `<html>` element; styles respond via `[data-theme="dark"]`/`[data-theme="light"]` selectors.

---

## Browser Support

- **Chrome / Edge** — Full support (localStorage, IndexedDB, ES6+).
- **Firefox** — Full support.
- **Safari** — Full support; ensure localStorage and IndexedDB are not disabled.
- **Mobile browsers** — Supported; layout is responsive (Tailwind breakpoints: `md`, `lg`).

---

## Summary

| Aspect        | Choice |
|--------------|--------|
| **Project**  | Gesturix — Sign Language Learning System |
| **Type**     | Static front-end web app (no backend) |
| **Languages**| ASL, FSL |
| **Stack**    | HTML5, CSS3, Tailwind CSS, Vanilla JS, localStorage, IndexedDB |
| **Entry**    | `index.html` → login/signup → `home.html` |

For questions or contributions, refer to the code comments in `script.js` and `stats.js` and the structure described in this README.
