# Datastify Website

Official website for **Datastify** — Information for Growth. Data and AI literacy for Nigerian youth.

**Live site:** https://crown-great02.github.io/Datastify-Website/

## Mission
Equipping primary, secondary, and out-of-school children across Nigeria with 21st-century data, AI, and software skills through:
- **Early Exposure** — Daily record-keeping activities for primary pupils to build data intuition
- **Practical Training** — Microsoft Office (Word, Excel, PowerPoint) for secondary students to excel in CBT and modern academics
- **Inclusive Access** — Digital literacy training for out-of-school youth

## Built with
- HTML, CSS, JavaScript (no frameworks)
- Formspree for the contact and enrollment forms
- Inter font (Google Fonts) + Font Awesome 6.4.0
- Cloudinary for logo/assets

## Run locally
Open `index.html` in your browser, or use the **Live Server** extension in VS Code
(right-click `index.html` → *Open with Live Server*).

## Structure
```
datastify-website/
├── index.html          # Main page markup
├── css/
│   └── styles.css      # All styling (1364 lines)
├── script.js           # Navigation, tabs, modal, forms, animations
├── README.md           # This file
└── .gitignore          # Ignores .DS_Store, Thumbs.db, node_modules/, .vscode/
```

## Key Features
- **Responsive design** — Mobile-first with hamburger drawer navigation
- **Tabbed course filtering** — All Programs / School / Individual (ITS) / Corporate (GTS)
- **Enrollment modal** — Accessible dialog with focus trapping
- **Formspree integration** — AJAX form submissions with toast notifications
- **Scroll animations** — IntersectionObserver fade-in for sections
- **Chart animation** — Animated bar chart in hero on scroll
- **Accessibility** — ARIA attributes, focus management, keyboard navigation

## Deployment
GitHub Pages from `main` branch. Push to `main` triggers automatic deploy.

## Formspree Endpoints
- Contact form: `https://formspree.io/f/mjybjvja`
- Enrollment form: `https://formspree.io/f/mjybjvja` (same endpoint, distinguished by hidden `formSource` field)

## Contact
- Email: datastify@gmail.com
- Phone/WhatsApp: +2347036234986
- HQ: Abeokuta, Ogun State, Nigeria
