# Обед и Ужин — Home Cookbook & Meal Finder

A lightweight, cozy single-file web app that solves the daily *"What should I cook today?"* question. Save your favorite home recipes and instantly discover what you can make from the ingredients you already have in your kitchen.

**Live Demo:** `https://x8lid.github.io/lunch-and-dinner/` *(replace with your GitHub Pages link)*

---

## Features

- **Add Dishes Easily (`+ Добавить блюдо`)**
  - Pick ingredients from categorized product chips with instant search, or type custom ones manually.
  - Optional dish title — if left blank, the app automatically generates a fitting dish name based on the ingredients.
  - Multiline notes for cooking proportions and tips.
  - Photo upload with automatic client-side image compression.

- **What to Cook? (`🥕 Что приготовить?`)**
  - Select ingredients currently available at home.
  - Smart matching with Russian word variations and synonyms (e.g., *картошка / картофель*, *помидоры / томаты*).
  - Displays ready-to-cook meals (`Всё есть!`) first, followed by almost-ready options showing exactly what needs to be bought (`Докупить`).

- **My Dishes (`📖 Мои блюда`)**
  - Search dishes by name or ingredient.
  - Mark favorites with a star (`⭐`) and toggle **«Избранное»** sorting.
  - Edit any recipe (name, ingredients, note, photo) in a dedicated modal.
  - Safe deletion with a confirmation dialog.

- **Offline-Ready & Private**
  - All recipes and photos are stored locally in the browser via `localStorage` — no backend or registration required.

---

## Tech Stack

- **HTML5**
- **CSS3** (Custom properties, Grid, Flexbox, responsive layout)
- **Vanilla JavaScript** (ES6+, `localStorage`, Canvas API for image compression)
- Zero dependencies, zero build step — runs from a single `index.html` file.

---

## Running Locally

1. Clone or download this repository.
2. Open `index.html` in any modern web browser.
