# Library Store Website - Implementation Plan

## Overview
Building a minimalist, Persian RTL library store website using HTML5, Tailwind CSS v4, and pure JavaScript.

## Design Principles
- **Minimalist:** Clean whitespace, simple typography, subtle shadows
- **Persian RTL:** Right-to-left layout, Vazirmatn font family
- **Accessible:** Friendly for all customer types, good contrast ratios
- **Responsive:** Mobile-first design with hamburger menu

## Features

### Sections
1. **Header/Navigation**
   - Logo (فروشگاه کتاب)
   - Navigation links (خانه, دسته‌بندی‌ها, درباره ما, تماس)
   - Cart icon with badge
   - Dark/Light mode toggle
   - Mobile hamburger menu

2. **Hero Section**
   - Welcoming headline
   - Subtitle/description
   - Search bar with icon
   - CTA button

3. **Featured Books Section**
   - Filter bar (category, price, sort)
   - Search functionality
   - Book cards grid
   - Book preview modal

4. **Categories Section**
   - Visual category cards
   - Icons for each category

5. **About Section**
   - Store description
   - Key features/benefits

6. **Testimonials Section**
   - Customer reviews
   - Star ratings

7. **Contact Section**
   - Contact form
   - Contact information

8. **Footer**
   - Links, social icons, copyright

### Book Card Features
- Book cover image
- Title
- Author
- Price
- Star rating
- Add to cart button
- Wishlist heart icon

### Functionality
- **Shopping Cart:** Slide-out sidebar, add/remove items, quantity adjustment, total calculation
- **Wishlist:** Toggle heart icons, save to localStorage
- **Dark Mode:** Toggle switch, persist preference
- **Mobile Menu:** Hamburger with slide-down navigation
- **Book Preview Modal:** Quick view with full details
- **Search & Filter:** Real-time search, category filter, price range, sort options

## Technical Stack
- **HTML5:** Semantic structure
- **Tailwind CSS v4:** Utility-first styling via CDN
- **JavaScript:** ES6+, no frameworks
- **Font:** Vazirmatn (Google Fonts)
- **Icons:** Lucide Icons via CDN

## Color Scheme
- **Light Mode:**
  - Background: #FAFAF9 (warm white)
  - Surface: #FFFFFF
  - Primary: #0D9488 (teal-600)
  - Secondary: #F59E0B (amber-500)
  - Text: #1F2937 (gray-800)
  - Muted: #6B7280 (gray-500)

- **Dark Mode:**
  - Background: #0F172A (slate-900)
  - Surface: #1E293B (slate-800)
  - Primary: #14B8A6 (teal-500)
  - Text: #F8FAFC (slate-50)

## Implementation Tasks
- [x] Create tasks.md plan
- [x] Create index.html structure
- [x] Implement CSS with Tailwind v4
- [x] Add JavaScript functionality
- [x] Test responsive design
- [x] Test all interactive features

## Implementation Complete ✅

**File Created:** `index.html`

### Features Implemented:
1. **Persian RTL Design** - Full right-to-left layout with Vazirmatn font
2. **Dark/Light Mode** - Toggle with localStorage persistence
3. **Shopping Cart** - Slide-out sidebar with add/remove/quantity controls
4. **Wishlist** - Heart toggle with localStorage persistence
5. **Book Preview Modal** - Quick view with full details
6. **Search & Filter** - Category filter, price sort, text search
7. **Mobile Responsive** - Hamburger menu, adaptive grid
8. **Smooth Animations** - Hover effects, transitions, micro-interactions

### Sections:
- Hero with search bar and stats
- Featured books with filtering
- Category cards (click to filter)
- About section with features
- Testimonials
- Contact form
- Footer

### Sample Books:
- 8 Persian and international bestsellers
- Realistic pricing in Toman
- Star ratings and reviews
- High-quality cover images
