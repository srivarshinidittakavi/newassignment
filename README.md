# Responsive Personal Portfolio (HTML + CSS)

A responsive personal portfolio webpage built with **HTML + CSS only** (no frameworks).  
This project demonstrates clean semantic markup, responsive design, and manual improvements after AI code generation.

## AI Tool Used
- **Lovable.dev** was used to generate the initial template (Tailwind + React scaffold).
- I extracted the base structure and converted it into plain HTML + CSS.

## Manual Edits
- Replaced the React root (`div#root` + `main.tsx`) with semantic HTML sections:
  - Header (logo + navigation)
  - Hero (headline, description, contact button)
  - About (short intro)
  - Skills (grid of 6+ skills)
  - Contact
  - Footer (social links)
- Converted Tailwind utilities into plain CSS classes and media queries.
- Added responsive breakpoints:
  - Desktop (≥1024px): nav links in a row, skills grid 3‑column.
  - Tablet (768–1023px): hero text reflows, skills grid 2‑column.
  - Mobile (≤767px): hamburger menu, stacked nav, skills grid 1‑column.
- Customized hero text, skills list, and footer links.
- Ensured no horizontal scroll and polished layout with consistent spacing.

## How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/srivarshinidittakavi/newassignment.git
