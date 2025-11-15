Title: React site scaffold for Vedic Hindi School with routing, components, and style system

Context

Client: Vedic Hindi School (Hindi language and Indian culture education).

Goals: Attract students, showcase programs, grow community, provide resources, collect inquiries.

Features: Enrollment/contact forms, blog, social integration, event calendar, resource downloads, forums (placeholder), newsletter, volunteer signup.

Tone: Warm, welcoming; include select Hindi examples like हिन्दी﻿ when contextual.

Brand: Indian flag colors; modern with cultural accents; Poppins (headings) + Figtree (body).

Tasks for Copilot

Create the project with Vite + React (JS) and install dependencies.

Commands to run in terminal:

npm create vite@latest vhs-site -- --template react

cd vhs-site && npm i react-router-dom clsx

npm i -D eslint prettier

Produce a src structure:

src/main.jsx, src/App.jsx

src/routes/{Home.jsx,About.jsx,Programs.jsx,Partnerships.jsx,Chapters.jsx,Knowledge.jsx,Contact.jsx}

src/components/{Header.jsx,Footer.jsx,Hero.jsx,Card.jsx,Accordion.jsx,Carousel.jsx,Testimonial.jsx,CTA.jsx,Gallery.jsx,EventList.jsx,Map.jsx,Form.jsx}

src/styles/{tokens.css, globals.css, layout.css, components.css, utilities.css}

src/assets/{logo.svg, placeholders}

Wire BrowserRouter and routes in App.jsx with a 404 fallback.

Implement a style system and responsive layout.

Build tokens.css with the provided palette and font stacks:

Primary #FF9933, Secondary #138808, Accent #000080, Background #FFFFFF, Text #333333, Background accent #F5F5F5.

Add fluid type scales for Poppins (headings) and Figtree (body) per the size table; create utility classes (container, grid, gap, stack, cluster).

Enforce accessibility: :focus-visible, high-contrast pairs, prefers-reduced-motion.

Create Header and Footer with navigation and social links.

Header: logo left, nav links right; mobile drawer; sticky; active link styles.

Nav items: Home, About, Programs, Partnerships, Global Chapters, Knowledge Hub, Contact.

Footer: Quick Links, Legal (Privacy/Terms/Accessibility), social icons, newsletter input (nonfunctional for now).

Build page sections per the detailed plan.

Home:

Hero: full‑width image, headline “Learn Language to Practise Culture and to Know Your Heritage.” and CTAs (Join a Class, Partner With Us, Volunteer).

About Our Mission: two‑column text+image.

Our Programs and Services: 3‑column icon cards.

What Our Students Say: testimonial carousel.

Join Our Community: full‑width CTA.

Cultural Events Gallery: grid gallery.

Get in Touch: two‑column info + contact form.

About:

Mini Hero, Our History (2‑col), Our Mission (single‑col), Meet Our Team (3‑col cards), Testimonials (carousel), Join Us (CTA).

Programs:

Mini Hero, Program Overview (2‑col), Student Credit Programs (3‑col), Teacher Certification (2‑col image+text), Community Teaching Circles (3‑col benefits), Cultural Storytelling (full‑width), Join Our Programs Today (CTA).

Partnerships:

Overview (hero), Benefits (2‑col list + rich text), Process (3‑col flow), Partner Testimonials (carousel), Join Network (CTA), FAQ (Accordion).

Global Chapters:

Mini Hero, About (2‑col), Benefits (3‑col icons), Testimonials (carousel), Upcoming Events (2‑col: list + map), Join a Chapter (CTA).

Knowledge Hub:

Mini Hero, Explore Resources (2‑col description + list), Latest Articles (3‑col loop grid placeholder), FAQ (Accordion), What Users Say (carousel), Join Community (CTA).

Contact:

Mini Hero, Contact Information (2‑col icons + text), Contact Form (name, email, subject, message), FAQ (Accordion), Location Map (embed), CTA (newsletter/social).

Build reusable components with accessibility.

Hero: props for title, subtitle, bgImage, ctas[].

Card: props for title, text, icon, href.

Accordion: button + aria-controls; panel hidden by default; keyboard support.

Carousel: buttons with aria-labels, role="region", aria-roledescription="carousel"; auto‑rotate with pause on hover/focus; reduced‑motion fallback.

Testimonial: quote, author, rating.

CTA: title, button text, href.

Gallery: responsive grid; lazy images.

EventList: items with date, title, short description.

Map: placeholder component with an iframe prop or static image fallback.

Form: semantic labels, required fields, aria-live status; client‑side validation.

Routing and content scaffolds.

Create the seven top‑level routes and fill each with the sections listed; use components to match layouts (single‑col, 2‑col, 3‑col).

Add a NotFound.jsx route for 404 with a link back home.

Forms and analytics placeholders.

Contact form: onSubmit posts to /api or /send.php (commented for now). Show success/error states and aria-live messages.

Add GA4 snippet in index.html and a simple trackEvent helper; instrument CTAs (Enroll/Partner/Volunteer) with onClick.

Performance & SEO utilities.

Add Helmet (optional) or a simple per‑route <title> update hook.

Lazy‑load noncritical images; preconnect fonts; ensure Lighthouse mobile ≥90.

Copilot Chat instructions (use these prompts in-line).

“Create tokens.css with CSS variables for the given color palette and a fluid type scale for Poppins and Figtree; include comments.”

“Implement a responsive Header.jsx with a mobile drawer and active link styles using react-router-dom NavLink.”

“Generate a Hero.jsx component with props for title, subtitle, background image, and ctas; include a reduced‑motion style.”

“Build an accessible Accordion.jsx with button + aria-controls + keyboard support.”

“Create a Carousel.jsx that supports auto‑rotate, previous/next buttons, and pausing on hover/focus with prefers-reduced-motion.”

“Scaffold Home.jsx with the seven sections listed and use the shared components; use placeholder images and copy.”

“Add SEO <title> and <meta name='description'> for each route; show a small helper hook to set document.title.”

“Write basic CSS utilities: container, grid (1–3 columns responsive), stack spacing, visually-hidden, focus-visible styles.”

Brand style implementation

Colors: Primary #FF9933, Secondary #138808, Accent #000080, Background #FFFFFF, Text #333333, Background accent #F5F5F5, Transparent #00000000.

Fonts: Poppins (headings), Figtree (body). Import via Google Fonts; assign font-weight per the size guide.

Headings scale: implement classes for Heading XL/L/M/S/XS/XXS; Body Large/Medium/Small per sizes provided.

Competitive cues to emulate

Add trust bar (accreditations) above the fold on program pages (Cognia, ISD, CBSE).

Clear “Book a Call / Check Credit Eligibility” CTA on Credit Program.

Parent-centric benefits, transparent schedules, and outcomes on program cards.

Deliverables Copilot should produce

All src files, routes, and components with working navigation and placeholder content matching the sitemap.

CSS files with tokens, globals, layout, components, and utilities.

index.html with GA4 placeholder, fonts, and meta viewport.

A README.md explaining how to run (npm i, npm run dev), how to build (npm run build), and where to fill real content and integrate forms/analytics.

After generation, run locally

npm i && npm run dev → visit http://localhost:5173

Iterate sections with Copilot Chat: “Refine the Programs 3‑card layout to include icons and equal-height cards,” etc.