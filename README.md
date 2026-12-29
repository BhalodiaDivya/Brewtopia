# Brewtopia ☕

A modern, multi-page café web application showcasing Brewtopia's menu, brand story, nationwide presence, promotional offers, customer reviews, authentication UI, and table reservation flow. Built with **HTML5**, **CSS3**, **Vanilla JavaScript**, and an optional **Flask + SQLite** backend API for storing table bookings.

---

## Table of Contents

- [Project Structure](#project-structure)
- [Pages & Sections](#pages--sections)
- [Menu Catalog (50 Items)](#menu-catalog-50-items)
- [JavaScript Features (`Cafe.js`)](#javascript-features-cafejs)
- [Design System & Styling](#design-system--styling)
- [Backend API (`bookmytable.py`)](#backend-api-bookmytablepy)
- [Getting Started](#getting-started)
- [Known Quirks & Future Improvements](#known-quirks--future-improvements)
- [Portfolio Project Details Content](#portfolio-project-details-content)

---

## Project Structure

```text
Brewtopia/
├── README.md
├── index.html                  # Main landing page (602 lines)
├── Cafe.css                    # Landing page stylesheet & design tokens (1,704 lines)
├── Cafe.js                     # Interactivity, animations & slider logic (267 lines)
├── coffee.css                  # Shared card-grid stylesheet for all menu pages (194 lines)
├── coffee.html                 # Coffee menu category (14 items)
├── fastfood.html               # Fast food menu category (12 items)
├── bakery.html                 # Bakery menu category (10 items)
├── cakes.html                  # Cakes & pastries menu category (5 items)
├── Mocktails.html              # Mocktails menu category (4 items)
├── Tea.html                    # Tea menu category (5 items)
├── bookmytable.html            # Table reservation form UI (localStorage)
├── bookmytable.py              # Flask + SQLite backend API for reservations
├── Login.html                  # Sign-in UI with email/password & social buttons
├── style-guide.md              # Reference CSS variables, fonts & tokens
├── images/                     # 45 template/decorative/event/service assets
├── *.jpg / *.png / *.webp / *.avif  # Product, gallery, hero & city images
├── index1.html                 # Earlier landing page draft
├── index.txt                   # Text snapshot/backup
├── demo.html                   # Standalone "Delicious Bites" prototype
├── BrewtopiaFF[1].pptx         # Project presentation deck
└── Updated Tailwind notes.pdf  # Reference study notes
```

**Asset Count:** 168 files/entries in `Brewtopia/` and 45 assets in `Brewtopia/images/`.

---

## Pages & Sections

### 1. Landing Page (`Brewtopia/index.html`)

| Section | Anchor | Details |
| --- | --- | --- |
| **Topbar** | — | Displays location (`Restaurant St, Delicious City, London 9578, UK`), hours (`Daily : 8.00 am to 10.00 pm`), phone (`+91 63563 49549`), and email (`brewtopia@gmail.com`). |
| **Preloader & Header** | — | Full-screen preloader cleared on `load`. Responsive navigation bar with mobile slide-out drawer, backdrop overlay, section links, contact sidebar, and **Login** button. |
| **Hero Carousel** | `#nav1` | 3-slide full-bleed hero showcase with staggered reveal animations, prev/next buttons, auto-slide every 7 seconds (paused on hover), `View Menu` CTA, and floating `Book A Table` badge linking to `bookmytable.html`. |
| **Menu Categories** | `#nav2` | 6 visual category cards arranged in 3 paired columns linking directly to `coffee.html`, `fastfood.html`, `bakery.html`, `cakes.html`, `Mocktails.html`, and `Tea.html`. |
| **Bestsellers** | — | Interactive 5-panel horizontal image accordion featuring signature drinks (`Bestseller.webp`, `Crunchyredhat.png`, `Cafemocha.jpg`, `Hazelnutoatcortado.jpg`, `Chocolatecortado.jpg`). |
| **Offers** | `#nav3` | Interactive 5-panel promotional accordion showcasing café deals (including Buy 1 Get 1, subscriber offer, sandwich combo, and Valentine's special). |
| **Our Presence** | `#nav4` | 8 regional showcase cards (`Gujarat`, `Maharashtra`, `Delhi`, `Rajasthan`, `Kerala`, `Madhya Pradesh`, `Banglore`, `Goa`) paired with animated metric counters: **2.2M Customers**, **870K Reviews**, **700 Outlets**, **227 Items**. |
| **Moments @ BREWTOPIA** | — | 18-photo visual gallery with staggered scroll-triggered reveal animations via `IntersectionObserver`. |
| **About** | `#nav5` | Two alternating image-and-copy blocks sharing the Brewtopia origin story (founded in 2001 in Churchgate, Mumbai). |
| **Reviews** | — | 5 pre-populated customer review cards with avatars and star ratings, plus a dynamic **Write Review** button that appends new reviews directly into `#custom_review`. |
| **Rate Us & Newsletter** | — | Combined rating card with social SVG buttons (Facebook, Instagram, X) and an email newsletter subscription form. |
| **Footer** | — | Multi-column footer with About Us, Quick Links, Contact info, Opening Hours, social icons, Google Play & App Store badges, and copyright (`Brewtopia © 2025`). |

### 2. Table Reservation (`Brewtopia/bookmytable.html`)

- Animated dark-blue reservation card featuring **Name**, **Email**, **Phone**, **Date**, **Time**, and **Number of Guests** (`1`–`20`).
- Validates that all fields are filled, serializes the booking to `localStorage` under the `booking` key, and displays a confirmation alert.

### 3. Authentication UI (`Brewtopia/Login.html`)

- Styled dark-blue **Sign In** card with email/password fields, `Forgot Password ?` link, gradient submit button, and social sign-in buttons (Google, Apple, X).

### 4. Draft & Supporting Files

- `Brewtopia/index1.html` — Earlier iteration of the landing page using the default `images/logo.svg` and preloader markup.
- `Brewtopia/demo.html` — Separate static prototype (`Delicious Bites`).
- `Brewtopia/index.txt` — Plain-text backup/draft file.
- `Brewtopia/style-guide.md` — Reference sheet of CSS custom properties, typography, and Ionicons imports.
- `Brewtopia/BrewtopiaFF[1].pptx` & `Brewtopia/Updated Tailwind notes.pdf` — Presentation deck and notes bundled in the folder.

---

## Menu Catalog (50 Items)

All 6 category pages share `Brewtopia/coffee.css`, displaying a **4-column card grid** with circular product photos, item titles, serving size & calorie notes, short descriptions, pricing in `₹`, and animated **Order** buttons with cart SVG icons.

| Category | File | Items | Price Range | Highlights |
| --- | --- | :---: | :---: | --- |
| **Coffee** | `coffee.html` | 14 | ₹100 – ₹349 | Barista Pride Latte, Toffee Nut Crunch Latte, Bomb on Cloud, Cafe Americano, Cafe Mocha, Cappuccino, Caramel Macchiato, Chocolate Cortado, Classic Hot Coffee, Cold Coffee, Crunchy Red Hat Mocha Latte, Doppio Frappuccino, Double Chocolate Chip Frappuccino |
| **Fast Food** | `fastfood.html` | 12 | ₹249 – ₹499 | Avocado Salsa Sandwich, Baked Cheese Baguette, Baked Pesto Veggie Sourdough, Basil Tomato Cheese Sandwich, BBQ Wrap, Chilli Paneer Sandwich, Paneer Tikka Grilled Sourdough, Paneer Tikka Sandwich, Scrambled Sourdough, Smoked Salami Sandwich, Spinach and Corn Sandwich, Tandoori Soya Chap Wrap |
| **Bakery** | `bakery.html` | 10 | ₹149 – ₹399 | Almond Butterscotch Cookie, Chocolate Chip Cookie, Cranberry Pinwheel, Cream Cheese Bagel, Double Chocolate Chip Cookie, Pav Bhaji Pull Apart, Raisin Swirl, Red Velvet Cookie, Reverse Vada Pav, Three Dip Chips |
| **Cakes** | `cakes.html` | 5 | ₹199 – ₹349 | Chocolate Silk Pastry, Cheese Chocolate Cake, Pumpkin Spiced Pastry, Classic Cinnamon Swirl, Red Velvet Cake |
| **Mocktails** | `Mocktails.html` | 4 | ₹100 – ₹299 | Mango Dragonfruit Refresher, Pink Drink, Lemon Mojito, Strawberry Acai Lemonade |
| **Tea** | `Tea.html` | 5 | ₹199 – ₹349 | Iced Green Tea Latte, Chai Tea Latte, English Breakfast Black Tea, Emperor's Clouds and Mist Green Tea, Iced Emperor's Clouds and Mist Green Tea |

---

## JavaScript Features (`Cafe.js`)

- **Preloader Dismissal** — Adds `.loaded` to `[data-preload]` and `document.body` on `window.load`.
- **Responsive Mobile Navbar** — Toggles `.active` on `[data-navbar]` and `[data-overlay]` plus `.nav-active` on `body`.
- **Scroll-Aware Header** — Activates header styling after `50px` scroll and hides/reveals based on scroll direction.
- **Hero Slider** — Supports next/previous button navigation, 7-second automatic rotation, and pauses autoplay on button hover.
- **Staggered Scroll Gallery** — Uses `IntersectionObserver` (`threshold: 0.3`) on `.moments` to reveal `.moments-items` sequentially with a `200ms` stagger.
- **Animated Metric Counters** — Smoothly increments `.counter` values to their `data-target` using `requestAnimationFrame`, formatting numbers into `L` (lakhs) and `M` (millions).
- **Dynamic Customer Reviews** — `addReview()` prompts the user for name, 1–5 star rating, and review text, then appends a new `.review-card` into `#custom_review`.

---

## Design System & Styling

- **Theme Palette (Active CSS in `Cafe.css` / `coffee.css` / `Login.html` / `bookmytable.html`):**
  - Background Deep Navy: `#051923` (`--eerie-black-1`)
  - Surface Blue: `#003554`
  - Primary Accent Blue: `#00a6fb` (`--photo-blue`)
  - Light Surface / Text: `#E2F3F4` (`--platinum`), `#FFFFFF`
  - Legacy reference palette in `style-guide.md` includes `--gold-crayola: hsl(38, 61%, 73%)` and dark smoky black tones.
- **Typography:**
  - `Forum` & `DM Sans` (landing page)
  - `Emilys Candy` (menu category headings)
  - `Poppins`, `Kaushan Script`, `Red Hat Display` (forms & secondary accents)
- **Icons:** Ionicons `5.5.2` (ES/nomodule CDN), Font Awesome kit (`bookmytable.html`), and inline SVGs for social links, cart buttons, and login providers.

---

## Backend API (`bookmytable.py`)

A lightweight **Flask** server backed by **SQLite** (`bookings.db`) that persists table reservations.

- **Database Table:** `bookings`
  - `id` (`INTEGER PRIMARY KEY AUTOINCREMENT`)
  - `name` (`TEXT`)
  - `email` (`TEXT`)
  - `phone` (`TEXT`)
  - `date` (`TEXT`)
  - `time` (`TEXT`)
  - `guests` (`INTEGER`)
- **Endpoint:** `POST /book-table`
  - **Request JSON:**
    ```json
    {
      "name": "Divya",
      "email": "divya@example.com",
      "phone": "+91 9876543210",
      "date": "2025-02-14",
      "time": "19:30",
      "guests": 4
    }
    ```
  - **Responses:**
    - `200 OK`: `{"message": "Table booked successfully!"}`
    - `400 Bad Request`: `{"error": "All fields are required"}`

> **Note:** `bookmytable.html` currently saves reservations to `localStorage` in the browser. Connecting it to `POST /book-table` (plus enabling CORS and serving static files if run on separate origins) will enable persistent database storage.

---

## Getting Started

### Option A: Open Static Frontend

1. Open `index.html` directly in a browser, **or**
2. Serve locally with Python to avoid relative path issues:
   ```bash
   python3 -m http.server 8000
   ```
   Then visit `http://localhost:8000`.

### Option B: Run the Table Booking Backend (Optional)

```bash
pip install flask
python3 bookmytable.py
```

The Flask API starts in debug mode on `http://127.0.0.1:5000` and automatically initializes `bookings.db`.

---

## Known Quirks & Future Improvements

- **Case-Sensitive Link:** `index.html` links to `login.html`, whereas the file is named `Login.html`. Rename the file or update the `href` for compatibility on Linux/case-sensitive hosts.
- **Form Integration:** Connect `bookmytable.html` to `POST /book-table` via `fetch()`, and wire up backend/state handling for the **Order** buttons (shopping cart), **Newsletter** form, and **Login** form.
- **Menu Cleanup:** Standardize minor typos and placeholder descriptions across menu cards (e.g., stray `<Colgroup></Colgroup>` tag in `bakery.html` and repeated mocha copy in `cakes.html`/`Tea.html`).
- **Accessibility & UX:** Replace `prompt()` dialogs in `addReview()` with an inline modal or form, and ensure all images have descriptive `alt` text.
- **Responsive Menu Grid:** Add media queries in `coffee.css` so the 4-column menu grid gracefully collapses to 2 columns on tablets and 1 column on mobile.
- **Cleanup:** Archive or remove unused draft files (`index1.html`, `demo.html`, `index.txt`) before production deployment.

---

## Portfolio Project Details Content

Use the structured content below directly on your **Portfolio Project Details** page.

### Header / Hero Metadata

- **Project Title:** Brewtopia — Modern Café Web Experience
- **Tagline:** A visually rich, multi-page café web application featuring an interactive 50-item menu, brand storytelling, animated metrics, dynamic reviews, and a table booking flow.
- **Category:** Frontend Web Development / Full-Stack Prototype
- **Role:** Designer & Developer (UI Design, Frontend Implementation, Basic Flask API)
- **Timeline / Year:** 2025
- **Tech Stack:** `HTML5`, `CSS3`, `Vanilla JavaScript`, `Python`, `Flask`, `SQLite`, `Ionicons`
- **Status:** Completed Frontend Prototype (with optional Flask/SQLite booking API)

### Short Summary (for Portfolio Card)

> Brewtopia is a multi-page café website designed with a bold dark-navy and electric-blue aesthetic. It combines an animated landing page, 6 categorized menu pages with 50 curated items, interactive accordions, scroll-triggered galleries, customer reviews, a sign-in UI, and a table reservation system powered by `localStorage` with a companion Flask + SQLite backend.

### Full Project Overview (Case Study Copy)

Brewtopia was built to reimagine how a modern coffee chain presents its brand online—moving beyond a plain static brochure into an engaging, visually driven café experience. The platform brings together every core customer touchpoint: discovering the café's atmosphere, browsing food and beverage categories, exploring seasonal offers, reading community reviews, and reserving a table.

Built from scratch without frontend frameworks, the project focuses on clean layout composition, CSS animations, DOM manipulation, and responsive navigation patterns—while pairing the frontend with a lightweight Python Flask + SQLite service to demonstrate full-stack table booking capabilities.

### Key Features

- **Animated Hero Slider:** Full-viewport 3-slide carousel with auto-rotation (7s interval), hover-pause controls, and staggered reveal animations.
- **6 Dedicated Menu Categories (50 Items):** Individual pages for **Coffee (14)**, **Fast Food (12)**, **Bakery (10)**, **Cakes (5)**, **Mocktails (4)**, and **Tea (5)** featuring calorie info, serving sizes, INR pricing, and animated Order buttons.
- **Interactive Accordion Showcases:** Smooth horizontal expanding accordions highlighting café **Bestsellers** and **Offers**.
- **Scroll-Triggered Animations:** `IntersectionObserver`-powered staggered reveal for the 18-photo *Moments @ BREWTOPIA* gallery and `requestAnimationFrame` metric counters (`2.2M` customers, `870K` reviews, `700` outlets, `227` items).
- **Dynamic Customer Reviews:** Pre-populated review grid with an interactive review submission feature that appends user ratings and comments live on the page.
- **Table Reservation Flow:** Dedicated booking page with form validation, `localStorage` persistence, and a companion **Flask + SQLite** `POST /book-table` API.
- **Authentication UI:** Polished dark-themed Sign In page with email/password inputs and social login options (Google, Apple, X).
- **Navigation & Accessibility Details:** Scroll-aware header that hides on downward scroll, mobile drawer menu with backdrop overlay, and topbar quick-contact links.

### Technical Challenges & What I Learned

- **Pure CSS Layout & Visual Systems:** Managed a large custom stylesheet (`1,700+` lines in `Cafe.css`) alongside a reusable component stylesheet (`coffee.css`) across 6 menu pages.
- **Smooth Client-Side Motion Without Libraries:** Implemented slider state management, hover-pausing timers, `IntersectionObserver` scroll choreography, and formatted counter animations purely in Vanilla JavaScript.
- **Full-Stack Foundations:** Designed a normalized SQLite table and RESTful `POST /book-table` endpoint in Flask with payload validation to prepare the booking experience for persistent server-side storage.
- **Real-World Deployment Considerations:** Identified improvements around case-sensitive file linking (`Login.html`), responsive breakpoints for multi-column grids, and separating UI prototypes from production APIs.

### Planned Next Steps (Future Roadmap)

- Connect the booking form directly to the Flask + SQLite backend with live confirmation states.
- Add a functional shopping cart drawer with add/remove/quantity controls and checkout summary across all 50 menu items.
- Replace `prompt()` review input with an accessible modal form and persist reviews in SQLite or `localStorage`.
- Introduce responsive CSS grid breakpoints for all menu pages and unify copy/alt-text across product cards.
