# Module 01: Persian RTL Library Store

This module is an AI-generated single-page bookstore website in Persian (RTL), built with HTML, Tailwind CSS (CDN), and vanilla JavaScript.

## Files in This Module

- `index.html` — complete UI + styles + scripts in one file
- `tasks.md` — implementation plan and completed feature list
- `PROMPT.md` — prompt used to generate this project

## How to Use

1. Open `01/index.html` in a modern browser.
2. Browse sections (home, books, categories, about, contact).
3. Test interactive features:
   - Dark/light mode toggle
   - Cart sidebar
   - Wishlist
   - Book preview modal
   - Search, category filter, and sort

## Tutorial (Teaching Flow)

### Step 1 — Understand the page structure

Review semantic sections in `index.html`:

- Navigation + mobile menu
- Hero section with search
- Book list and filters
- Categories, about, testimonials, contact, footer

### Step 2 — Understand data and rendering

Find the book data array in JavaScript and how cards are rendered into `#booksGrid`.

### Step 3 — Learn state management

Check how these states are handled in JavaScript:

- `cart`
- `wishlist`
- `filteredBooks`
- theme preference

### Step 4 — Learn event-driven behavior

Review event listeners for:

- Filter dropdowns
- Search inputs
- Cart actions (+ / - / remove)
- Modal open/close
- Mobile menu and theme toggle

### Step 5 — Learn persistence

Study `localStorage` usage for:

- Theme mode
- Wishlist
- Cart data

## Code Teaching Notes

### 1) UI Layer

- Tailwind utility classes control layout, spacing, and responsive behavior.
- Custom CSS handles animation/transition details (card hover, cart slide, modal fade).

### 2) Logic Layer

- JavaScript updates DOM based on user actions.
- Render functions create the visible UI from current state.
- Helper functions format prices and update badges/totals.

### 3) Feature Patterns Used

- **Declarative rendering style:** render from data/state instead of manually editing many nodes.
- **Single-file MVP approach:** easy to study in early course stages.
- **Progressive enhancement:** starts as static HTML, then adds interactivity.

## Suggested Student Exercises

1. Add a new book category and update filters.
2. Add form validation for contact section.
3. Add cart checkout success message.
4. Split JavaScript into a separate file for better maintainability.

## Learning Outcome

After this module, students should be able to:

- Build a responsive RTL landing page
- Implement client-side filtering and cart behavior
- Use `localStorage` for simple persistence
- Organize front-end logic in a practical, reusable pattern