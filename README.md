3-Column Preview Card Component

A fully responsive 3-column preview card component built with semantic HTML5, modern CSS, and accessibility-first principles. This project demonstrates component-level design, CSS grid mastery, and maintainable, scalable frontend architecture.

🔹 Table of Contents

Overview

Features

Technologies

Code Highlights

Responsive Design

Accessibility

Setup

Author

🔹 Overview

This component replicates the Frontend Mentor 3-column preview card challenge, focusing on clean, semantic markup and modern CSS techniques. Each card represents a car type (Sedans, SUVs, Luxury) with an icon, heading, description, and a call-to-action link.

The goal was to produce a production-ready, maintainable UI component suitable for integration in larger web applications.

🔹 Features

Semantic HTML5: <main>, <ul>, <li>, <article>, <footer> for proper structure

Responsive CSS Grid: Auto-fitting cards with minmax for flexible layouts

Modern CSS Techniques: clamp(), CSS variables, rem units, BEM-inspired naming

Interactive UX: Card hover animations, accessible links

Accessible: Decorative images hidden from screen readers (aria-hidden="true"), proper heading hierarchy

Scalable & Maintainable: Variables for colors, fonts, and reusable CSS classes

🔹 Technologies

HTML5 – Semantic markup

CSS3 – Grid, Flexbox, transitions, variables, responsive design

Google Fonts – Modern typefaces for typography

VS Code / Live Server – Development environment

🔹 Code Highlights
Semantic HTML
<ul>
  <li class="model model--sedan">
    <article>
      <img src="./images/icon-sedans.svg" alt="" aria-hidden="true">
      <h2>Sedans</h2>
      <p>Choose a sedan for its affordability and excellent fuel economy...</p>
      <footer class="article__footer">
        <a href="/sedans">Learn More</a>
      </footer>
    </article>
  </li>
</ul>

Modern CSS
ul {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 2rem;
}

.model--sedan {
  background-color: var(--Gold-500);
  color: var(--transparent-white);
}

li:hover {
  transform: translateY(-5%);
  transition: transform 0.3s ease-in-out;
}

🔹 Responsive Design
Breakpoint	Layout Changes
Desktop (1280px+)	3-column grid
Tablet (768px–1024px)	Auto-fit cards, reduced margin-top
Mobile (<768px)	Single-column stacking, responsive padding
Small Mobile (<480px)	Full-width cards, minimal margin-top
🔹 Accessibility

Decorative images are hidden from assistive tech with aria-hidden="true"

<h2> headings per article ensure semantic hierarchy without unnecessary <h1> abuse

Links are keyboard-navigable and visually distinct

Color contrast optimized for readability on dark background cards

🔹 Setup

Clone the repository:

git clone https://github.com/yourusername/3-column-preview-card.git


Open index.html in your browser, or serve locally using Live Server:

code .  # Open in VS Code


Start building on top of this scalable component!

🔹 Author

Alin MIREA – Frontend Developer

GitHub

Frontend Mentor

Email

💡 Senior Developer Highlights for Employers

Demonstrates semantic and accessible HTML5

Shows modern CSS mastery: grid, flex, variables, transitions

Responsive and scalable UI design

Clean, maintainable, production-ready code

Designed with component architecture mindset, suitable for integration into larger projects