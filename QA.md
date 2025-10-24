yeQA Checklist — 10X Media Landing

Quick smoke tests

- [ ] Start local server and open index.html and index-tailwind.html
  - Command (PowerShell):
    python -m http.server 8000 --directory .
- [ ] Check hero loads, CTA buttons visible, Calendly embed appears after scroll (or open in new tab)
- [ ] Ensure Testimonials show 3 cards and hover lift works
- [ ] Pricing cards visible and payment modal opens on "Start" click
- [ ] Contact form validation: empty submit shows inline errors; valid submit shows success (simulate or Formspree)
- [ ] Auth modal opens and tabs switch (Login/Sign up)
- [ ] Back-to-top appears after scrolling and returns to top when clicked

Accessibility

- [ ] Skip link is focusable and works (press Tab at page load)
- [ ] All interactive elements have focus styles (buttons, links, form inputs)
- [ ] Images have alt text
- [ ] Form inputs have labels or meaningful placeholders
- [ ] Color contrast checks (WCAG AA) for body text and buttons

Performance & security

- [ ] Calendly iframe lazy-loads (check network tab)
- [ ] No console errors in the browser
- [ ] Form action uses HTTPS; for payments, Stripe backend required

Follow-ups

- Replace placeholder images and logos with production images
- Replace Formspree placeholder ID with your form ID or integrate EmailJS/server endpoint
- Integrate Stripe Checkout or Payment Intents on a secure backend
- Add automated tests (Cypress or Playwright) for critical flows

Report issues and I'll fix them as needed.
