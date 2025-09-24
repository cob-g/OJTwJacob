# Components

This page documents the UI components, their expected markup, and how they integrate with the public JavaScript API in `src/script.js`.

---

## Sections

Sections are containers toggled by `showSection(sectionId)`. Each must have class `section-content` and a unique `id`.

Example:
```html
<section id="home" class="section-content"> ... </section>
<section id="about" class="section-content hidden"> ... </section>
```

On load, `showSection('home')` is called to set the default view.

---

## Navigation

Desktop buttons typically use class `nav-btn`; mobile menu items use `mobile-nav-btn`. Buttons call `showSection('...')` and mobile items may also call `toggleMobileMenu()` to close the menu.

Example (desktop):
```html
<button class="nav-btn" onclick="showSection('about')">About</button>
```

Example (mobile):
```html
<button class="mobile-nav-btn" onclick="showSection('daily'); toggleMobileMenu()">Daily</button>
```

Active styles are applied automatically by `showSection` to any button whose `onclick` references the active section id.

---

## Mobile menu

The mobile menu toggles via `toggleMobileMenu()` and a button with `id="mobileMenuBtn"`.

Example structure:
```html
<button id="mobileMenuBtn" type="button">Menu</button>
<div id="mobileMenu" class="hidden">
  <button class="mobile-nav-btn" onclick="showSection('home'); toggleMobileMenu()">Home</button>
  <button class="mobile-nav-btn" onclick="showSection('about'); toggleMobileMenu()">About</button>
  <!-- more items -->
  
</div>
```

---

## Dark mode toggle

Dark mode is toggled by a button with `id="darkModeToggle"`. The code adds/removes the `dark` class on `<html>` and stores the selection in `localStorage.theme`.

Example:
```html
<button id="darkModeToggle" type="button">Toggle dark mode</button>
```

Ensure your Tailwind config or classes support `dark:` variants.

---

## Modals

Generic modals open with `openModal('modalId')` and close with `closeModal('modalId')`. Clicking the overlay (outer container) or pressing Escape also closes modals.

Recommended markup:
```html
<div class="group cursor-pointer" onclick="openModal('modal1')">Open</div>

<div id="modal1" class="modal fixed inset-0 bg-black/75 hidden z-50 flex items-center justify-center p-4" onclick="closeModal('modal1')">
  <div class="bg-white rounded-xl shadow-xl p-6 max-w-lg w-full" onclick="event.stopPropagation()">
    <h3 class="text-lg font-semibold">Modal title</h3>
    <p>Modal body...</p>
    <button class="mt-4" onclick="closeModal('modal1')">Close</button>
  </div>
</div>
```

---

## Image gallery lightbox

Thumbnails call `expandImage(this)` to open the lightbox. The lightbox is implemented with `#imageModal` and `#expandedImage` and closes via overlay click or Escape.

Structure:
```html
<!-- Thumbnail(s) -->
<img src="gallery/photo1.jpg" alt="Photo 1" onclick="expandImage(this)" />

<!-- Lightbox overlay -->
<div id="imageModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/80">
  <img id="expandedImage" src="" alt="Expanded image" class="w-full max-h-[90vh] object-contain" />
  <button class="absolute -top-12 right-0" onclick="closeImageModal()">Close</button>
</div>
```

---

## Daily report accordion

The Daily section (`#daily`) contains multiple `<details>` items. The "View All Reports" button (`#viewAllBtn`) toggles all items via `toggleAllReports()` and updates its label.

Important:
- The button must contain a descendant with the class `.relative` for the label/icon to be updated.

Example:
```html
<section id="daily" class="section-content hidden">
  <button id="viewAllBtn" onclick="toggleAllReports()">
    <span class="relative">View All Reports</span>
  </button>

  <details>
    <summary>Day 1</summary>
    <div>...</div>
  </details>
  <!-- more details... -->
</section>
```

---

## AOS (Animate On Scroll)

The project includes AOS via CDN and initializes it on page load with sensible defaults. To animate an element, add a `data-aos` attribute such as `data-aos="fade-up"`.

Example:
```html
<div data-aos="fade-up">I will fade up when scrolled into view.</div>
```

Refer to the AOS docs for the full list of animations.

---

## Charts (Chart.js)

Chart.js is loaded via CDN. Define `initializeCharts()` to create your charts and ensure the corresponding `<canvas>` elements are present.

Example:
```html
<canvas id="myChart"></canvas>
```

Then implement `initializeCharts()` to instantiate a `Chart` using the canvas context.

---

## Firebase

`src/index.html` contains a module script that initializes Firebase using the Web SDK. Update the configuration for your project as needed. This integration is independent of the functions in `src/script.js`.

