# Lumen Learn – Online Learning Platform

**Capstone – Responsive Website Project (Web Dev I, Lab Assignment 5)**
**Student:** Shubham Yadav  **Roll No.:** 2601060202
**Theme:** Online Learning Platform

## Description
A responsive, static landing page for an online course platform, built with only HTML5 and CSS3 (no JavaScript).

### Sections implemented
- **Header / Nav** – logo, brand name, internal navigation links, "Skip to main content" link, CSS-only hamburger menu on small screens.
- **Hero** – headline, tagline, search form, highlight stats, illustration, and a keyframe fade/slide-in animation.
- **Categories** – six category links with inline SVG icons.
- **Featured courses** – filter sidebar (`<aside>`, visual only) and a grid of six course cards (`<article>`).
- **Testimonials** – three learner quotes with avatars.
- **Pricing** – three plans, with the middle plan highlighted.
- **FAQ** – accordion built with `<details>` / `<summary>`.
- **Contact form** – labelled fields, `required`, placeholders.
- **Footer** – contact/navigation links, SVG social icons, copyright.

## Layout techniques
- **Flexbox:** header, navigation, footer, card meta rows, search bar.
- **CSS Grid:** categories, course cards, testimonials, pricing, contact layout, sidebar + content.
- **CSS variables** (`:root`) for colours, fonts, spacing, radius and shadows; relative units (`rem`, `%`, `clamp()`).
- **Semantic HTML:** `header`, `nav`, `main`, `section`, `article`, `aside`, `footer`, `figure`, `blockquote`.
- **Accessibility:** meaningful `alt` text, `aria-label`s, labels on all form fields, visible focus styles, reduced-motion support.

## Breakpoints
| Range | Behaviour |
|---|---|
| ≥ 1400px | Larger root font size and wider container |
| ≥ 1024px (desktop) | Full multi-column layout, sidebar beside courses |
| ≤ 1023px | 3-column categories, sidebar moves above the courses |
| ≤ 768px (tablet) | All grids become single-column, header items stack into a hamburger menu |
| ≤ 480px (mobile) | 2-column categories, stacked search form, tighter spacing |

## How to run
1. Download or clone this repository.
2. Open `index.html` in any modern browser (no build step needed).
3. Optional GitHub Pages link: _add your link here after publishing_.

## Project structure
```
index.html
style.css
images/               (SVG illustrations, avatars, logo)
screenshot-desktop.png
screenshot-mobile.png
README.md
```
Fonts: Bricolage Grotesque and Source Sans 3 via Google Fonts (system fonts are used as fallback when offline).
