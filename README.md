# Vasant Jevengekar – Portfolio (Static Site)

A modern, responsive personal portfolio showcasing projects, skills, and contact information. Built as a lightweight static site with HTML, CSS, and vanilla JavaScript, featuring subtle animations, a mobile-friendly navigation, and links to featured work.

## Features
- **Responsive layout** across desktop, tablet, and mobile
- **Sticky, animated navbar** with active section highlighting
- **Hero section** with animated gradient shapes and CTA buttons
- **About section** with quick stats
- **Skills section** with progress indicators and reveal-on-scroll animations
- **Projects showcase** with external links to live demos
- **Contact section** with email launcher and essential info
- **Lightweight animations** using CSS keyframes and IntersectionObserver

## Tech Stack
- **HTML5** for structure
- **CSS3** for styling and animations
- **JavaScript (ES6+)** for interactivity (menu toggle, smooth scroll, observers)
- **Font Awesome** (CDN) for icons

## Project Structure
```
├─ index.html     # Main page markup
├─ style.css      # Styles, layout, animations, responsive rules
└─ script.js      # Navbar toggle, scroll handling, form handling, animations
```

## Getting Started
This is a static site—no build step required.

- **Open locally**
  - Double-click `index.html` or open it in your browser.
  - For best DX, use a live-reload server (e.g., VS Code Live Server).



## Development Notes
- Mobile menu toggles via the hamburger icon (`.nav-menu.active`).
- Section reveal animations are triggered via `IntersectionObserver`.
- Skill progress bars animate on entering the viewport.
- Contact form uses a `mailto:` link to open the default email client and then resets the form.

## Deployment
Because it’s static, you can deploy easily to any static host:

- **GitHub Pages**
  1. Push the repository to GitHub.
  2. In Repo Settings → Pages, choose the `main` branch (root) and save.
  3. Access the site at the provided URL.

- **Netlify / Vercel**
  - Drag-and-drop the folder into Netlify, or connect the Git repo.
  - No build command required. Publish directory is the project root.

## SEO & Meta
- Update the `<title>` in `index.html` as needed.
- Consider adding meta description, social preview (Open Graph/Twitter) tags for better sharing.

## Customization
- Replace project links in the **Projects** section inside `index.html`.
- Tweak colors via CSS variables in `:root` within `style.css`.
- Update contact details in the **Contact** section.

## Attributions
- Icons: Font Awesome (CDN).

## License
No license specified. If you intend to open-source this project, consider adding an MIT License by creating a `LICENSE` file and updating this section accordingly.

## Contact
- Portfolio: https://vasant-jevengekar-portfolio.vercel.app/
- GitHub: https://github.com/Vasantjv-2005
- LinkedIn: https://www.linkedin.com/in/j-vasant-3226612b5/
- Email: vasantjv2005@gmail.com

