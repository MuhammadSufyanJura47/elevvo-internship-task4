# Task 4 — Personal Blog Homepage (Filter + Search + Pagination) with Three.js Aurora Background

## Introduction
This project is **Task 4** of my **Elevvo Front-End Web Development Tasks** series.  
It’s a stylish **Personal Blog Homepage** that displays posts in a modern card grid and provides real, user-friendly browsing tools like **category filtering**, **title search**, **sorting**, and **pagination**.

To make the UI feel unique and immersive, the page also includes a **Three.js “Aurora + Particles” animated background** (custom shaders for twinkling stars + flowing aurora ribbons) running behind the content while keeping interactions smooth and readable.

## Key Features / Functions
### 1) Blog Post Card Grid (Modern UI)
- Displays posts as responsive cards with:
  - Cover image + category tag
  - Title + short description
  - Date metadata
- Smooth entrance animation for cards with staggered timing.
- “Sheen” hover effect that tracks pointer position by updating CSS variables (`--mx`, `--my`).

### 2) Category Filter (Chips)
- One-click filtering by category:
  - **All / Tech / Travel / Food**
- Active chip styling for clear feedback.
- Updates mini stats (selected category + total posts count).

### 3) Search by Title
- Real-time search that filters posts by matching the query against titles.
- Automatically resets to page 1 when the search query changes.

### 4) Sorting
- Sort options:
  - **Newest**
  - **Oldest**
  - **Title (A–Z)**
- Applied together with category + search filters.

### 5) Pagination + Results Summary
- Adjustable posts per page (**6 / 9 / 12**).
- Prev / Next navigation buttons with correct disabled states.
- Displays a helpful summary:
  - “Showing X–Y of Z • Page N/M”
- Shows an “empty state” message when no posts match filters.

### 6) Reset Controls
- A single **Reset** button restores defaults:
  - Category: All
  - Search: empty
  - Sort: Newest
  - Page: 1

### 7) Three.js Animated Background (Aurora + Particles)
- Fullscreen WebGL background with:
  - **Twinkling star particles** using a custom shader (varying brightness + subtle drift).
  - **Two aurora ribbon planes** with additive blending and animated noise.
- Mouse-parallax effect for depth (aurora + stars shift subtly with pointer movement).
- Designed to stay visually subtle so it doesn’t compete with readable UI content.

## Tech Stack / Tools Used
- **HTML5** — semantic structure
- **CSS3**
  - Responsive grid layout
  - Modern glass/gradient styling
  - Hover tracking using CSS variables
  - Animations (staggered card reveal + transitions)
- **JavaScript (Vanilla)**
  - Filter + search + sort + pagination logic
  - Dynamic DOM rendering
  - Smooth UI updates and disabled button states
- **Three.js (CDN)**
  - WebGLRenderer + PerspectiveCamera + Scene
  - ShaderMaterials for stars + aurora ribbons
  - Additive blending + animation loop

## How to Run Locally
1. Clone/download the repository.
2. Open `index.html` in a modern browser (internet required for Three.js CDN).
3. Try filtering categories, searching titles, changing sort order, and paginating results.

## Notes
- This project uses mock post data (front-end only).
- The background shaders can be customized (colors, intensity, noise scale) inside the Three.js section of the script.

---
✅ *Completed as part of the Elevvo internship front-end task set.*
