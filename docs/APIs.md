# Public JavaScript API

All functions are defined in `src/script.js` and are available globally for use in inline handlers or programmatic calls.

Dependencies and assumptions:
- Sections are wrapped in elements with class `section-content` and unique `id`s.
- Navigation buttons use classes `nav-btn` and/or `mobile-nav-btn`.
- Optional mobile menu element with `id="mobileMenu"`.
- A gallery image modal uses `#imageModal` and `#expandedImage`.
- Daily report accordion lives under `#daily` and uses `<details>` elements.

---

## showSection(sectionId)
Signature: `showSection(sectionId: string): void`

Switches visible section, updates active nav button styling, closes the mobile menu if open, and scrolls to top.

Parameters:
- `sectionId` — The `id` of the section to show (e.g., `"home"`, `"about"`).

Side effects:
- Adds `hidden` to all `.section-content` and removes it from the target section.
- Removes active styles from `.nav-btn, .mobile-nav-btn` and applies active styles to the button(s) whose `onclick` references the given `sectionId`.
- Closes `#mobileMenu` if present and open.
- Calls `window.scrollTo(0, 0)`.

Examples:
```html
<!-- Desktop nav button -->
<button class="nav-btn" onclick="showSection('about')">About</button>

<!-- Mobile nav button that also closes the menu -->
<button class="mobile-nav-btn" onclick="showSection('daily'); toggleMobileMenu()">Daily</button>
```
```html
<!-- Section containers -->
<section id="home" class="section-content">...</section>
<section id="about" class="section-content hidden">...</section>
```

---

## toggleMobileMenu()
Signature: `toggleMobileMenu(): void`

Toggles the `hidden` class on the element with `id="mobileMenu"`.

Assumptions:
- A trigger with `id="mobileMenuBtn"` exists and is wired in `script.js`.

Examples:
```html
<button id="mobileMenuBtn" type="button">Menu</button>
<div id="mobileMenu" class="hidden"> ... mobile links ... </div>
```

---

## openModal(modalId)
Signature: `openModal(modalId: string): void`

Shows a modal by `id`, removes `hidden`, and disables page scroll.

## closeModal(modalId)
Signature: `closeModal(modalId: string): void`

Hides a modal by `id` and restores page scroll.

Recommended structure:
```html
<!-- Trigger -->
<div onclick="openModal('modal1')">Open Modal 1</div>

<!-- Modal (overlay) -->
<div id="modal1" class="modal fixed inset-0 hidden" onclick="closeModal('modal1')">
  <div class="bg-white" onclick="event.stopPropagation()">
    <button onclick="closeModal('modal1')">Close</button>
    <!-- modal content -->
  </div>
  <!-- Pressing Escape will also close any .modal -->
  <!-- The overlay click closes the modal via the onclick on the outer div -->
  <!-- AOS, Tailwind classes, and your own classes may be added as needed -->
  
  
</div>
```

---

## toggleAllReports()
Signature: `toggleAllReports(): void`

Expands or collapses all `<details>` within `#daily`, and updates the label of the button `#viewAllBtn`.

Requirements:
- The button contains a descendant with class `.relative` where the label/icon is injected.

Example markup:
```html
<section id="daily" class="section-content hidden">
  <button id="viewAllBtn" onclick="toggleAllReports()">
    <span class="relative">View All Reports</span>
  </button>

  <details>
    <summary>Day 1</summary>
    <div>...</div>
  </details>
  <details>
    <summary>Day 2</summary>
    <div>...</div>
  </details>
</section>
```

---

## expandImage(img)
Signature: `expandImage(img: HTMLImageElement): void`

Shows the image lightbox by setting `#expandedImage` to the clicked image's `src`/`alt`, shows `#imageModal`, and disables page scroll.

## closeImageModal()
Signature: `closeImageModal(): void`

Hides the lightbox and restores scroll.

Required structure:
```html
<!-- Thumbnail -->
<img src="thumb.jpg" alt="Report" onclick="expandImage(this)" />

<!-- Lightbox -->
<div id="imageModal" class="hidden" >
  <img id="expandedImage" src="" alt="" />
  <button onclick="closeImageModal()">Close</button>
</div>
```

Additionally:
- Clicking the overlay area of `#imageModal` closes it (via an event listener in `script.js`).
- Pressing Escape closes the image modal.

---

## Dark mode toggle (UI action)

An event listener on the button with `id="darkModeToggle"` toggles the `dark` class on `document.documentElement` and persists the choice to `localStorage.theme`.

Example:
```html
<button id="darkModeToggle" type="button">Toggle dark mode</button>
```

---

## AOS initialization

On `DOMContentLoaded`, AOS is initialized with duration, easing, and once options. To animate an element, add a `data-aos` attribute:

```html
<div data-aos="fade-up">Animated in on scroll</div>
```

Configure in `src/script.js` under the `DOMContentLoaded` handler.

---

## Chart initialization hook: initializeCharts()

`initializeCharts()` is called on `DOMContentLoaded` but is not defined in this repository. Define it to initialize any Chart.js charts you add to the page.

Example definition:
```html
<!-- Somewhere in your HTML -->
<canvas id="myChart"></canvas>

<!-- In script.js (or another JS file loaded before DOMContentLoaded fires) -->
<script>
function initializeCharts() {
  const canvas = document.getElementById('myChart');
  if (!canvas || !window.Chart) return;
  const ctx = canvas.getContext('2d');
  new Chart(ctx, {
    type: 'bar',
    data: { labels: ['A','B'], datasets: [{ label: 'Example', data: [5, 8] }] },
    options: { responsive: true }
  });
}
</script>
```

---

## Global behaviors

- Footer year: The element with `id="currentYear"` is set to the current year on page load.
- Escape key: Pressing Escape closes all elements with class `.modal` and also closes the image lightbox if open.

