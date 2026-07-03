# InAmigos Foundation — NGO Awareness Webpage (Task 1)

A basic, clean HTML & CSS awareness page for InAmigos Foundation, built using verified information collected from the official website.

## Sources used (for content accuracy)

- Homepage: https://inamigosfoundation.org.in/
- About Us: https://inamigosfoundation.org.in/page/About-Us
- Gallery: https://inamigosfoundation.org.in/gallery
- Volunteer form (linked in "Become a Volunteer"): https://forms.gle/AB4c1hLaDDmtrKGU7
- Donation link (linked in "Donate Now" / "Donate"): https://rzp.io/l/kWQ87HP
- Official Instagram: https://www.instagram.com/inamigos/
- Official Facebook: https://www.facebook.com/inamigos.inamigos

All facts (founding date, founder, registrations, project names/stats, volunteer/state/beneficiary counts, address, contact details) are taken directly from the sources above and re-written in original wording — nothing is invented. Gallery and section images are pulled directly from the foundation's own official gallery, so they reflect real InAmigos Foundation activities rather than generic stock photos.

## Sections included

1. **Hero** — NGO name, tagline, background image, Become a Volunteer + Donate buttons
2. **About Us** — introduction, vision, mission, values, registration/certification details
3. **Ongoing Projects** — all 6 real initiatives: Seva, BachpanShala, Jeev, Udaan, Prakriti, Vikas
4. **Social Impact** — real stats from the homepage (200+ volunteers, 28 states, 6 causes, 50,000+ beneficiaries)
5. **Gallery** — 6 photos from the official gallery
6. **Call to Action** — Volunteer / Donate / Contact Us
7. **Footer** — email, phone, address, official website link, social media, copyright

## Design enhancements (Task 2)

- Switched the base font from Segoe UI to **Poppins** (via Google Fonts)
- Navbar now has a **frosted-glass blur** background with an **animated underline** on link hover
- Hero section **fades and slides in** on page load (staggered per element)
- Added a **"Learn More"** button in the hero that smooth-scrolls to the About section
- Vision / Mission / Values cards now **lift with a shadow** on hover
- Project cards gained a **green top accent border** and an **image zoom** effect on hover
- Added **Font Awesome icons** to the Social Impact stat boxes and the Footer (address, email, phone, website, Instagram, Facebook)
- Increased **shadow depth and corner radius** across cards, the about image, and gallery photos for a more premium feel
- Enabled `scroll-behavior: smooth` site-wide for anchor navigation
- Increased section padding for more breathing room between sections

## Folder structure

```
InAmigos-Awareness-Task1/
├── index.html
├── style.css
└── README.md
```

## Running it

Open `index.html` directly in a browser — no build step or dependencies required.

## Note on submission

Per the task's submission format, you'll still need to:
- Upload this folder to your Drive and share the link
- Take screenshots of the live page (open `index.html` in a browser, or view it as an artifact, and capture each section)
