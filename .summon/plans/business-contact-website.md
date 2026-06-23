---
status: pending
title: Business Contact Website
---

## Overview
A bold & modern single-page business website with an About section and a customer contact form. All business-specific text (name, description, etc.) will use clear placeholder content so the owner can swap it in easily.

## Steps

1. **Set up the project foundation**
   - Create `/app/src/styles/global.css` starting with `@import "tailwindcss";` and add any base body styles (dark background, default font).
   - Create `/app/src/main.tsx` importing the global CSS and rendering the root `App` component.
   - Create `/app/index.html` as the Vite HTML entry point referencing `main.tsx`.
   - Create `/app/vite.config.ts` using the `@tailwindcss/vite` plugin.
   - Create `/app/tsconfig.json` and `/app/tsconfig.app.json` with path alias `@/` pointing to `src/`.
   - Create `/app/package.json` with all required dependencies: `react`, `react-dom`, `vite`, `@vitejs/plugin-react`, `@tailwindcss/vite`, `tailwindcss`, and TypeScript types.
   - Expected outcome: project boots with a blank screen, no errors.

2. **Create shared types**
   - Create `/app/src/types/contact.ts` defining a `ContactFormData` type with fields: `name`, `email`, `message`.
   - Expected outcome: type is available for reuse across components.

3. **Build the Navbar component**
   - Create `/app/src/components/Navbar.tsx`.
   - Shows the business name/logo on the left (placeholder: "YourBusiness").
   - Navigation links on the right: About, Contact — clicking each smoothly scrolls to the matching section.
   - Bold, dark background with high-contrast text. Full-width, sticky at the top.
   - Expected outcome: a sticky top bar with logo and scroll-to links.

4. **Build the Hero section component**
   - Create `/app/src/components/Hero.tsx`.
   - Full-viewport-height section with a bold headline (placeholder: "We Get The Job Done"), a short subheading (placeholder: "Professional service you can count on"), and a prominent "Get In Touch" button that scrolls down to the contact section.
   - Bold modern style: large typography, strong contrast, minimal layout.
   - Expected outcome: a striking full-screen welcome banner.

5. **Build the About section component**
   - Create `/app/src/components/About.tsx`.
   - Section with an `id="about"` anchor for scroll navigation.
   - Contains a heading ("About Us"), a paragraph of placeholder business description text, and optionally a simple two-column layout with a highlight stat or value prop on one side.
   - Expected outcome: a readable, well-styled About section.

6. **Build the Contact Form component**
   - Create `/app/src/components/ContactForm.tsx`.
   - Section with an `id="contact"` anchor.
   - Contains a heading ("Get In Touch"), and a form with fields: Full Name, Email Address, Message (textarea), and a Submit button.
   - Uses the `ContactFormData` type from `/app/src/types/contact.ts`.
   - On submit, validates that all fields are filled, shows a bold inline success message ("Thanks! We'll be in touch soon."), and resets the form. No external API needed.
   - Styled boldly: large inputs, high contrast, strong submit button.
   - Expected outcome: a functional contact form with client-side validation and success feedback.

7. **Build the Footer component**
   - Create `/app/src/components/Footer.tsx`.
   - Simple footer with the business name (placeholder), a short tagline, and a copyright line.
   - Dark background consistent with the overall bold/modern theme.
   - Expected outcome: a clean, minimal footer at the bottom of the page.

8. **Assemble the full page in App**
   - Create `/app/src/App.tsx` composing: `Navbar`, `Hero`, `About`, `ContactForm`, `Footer` stacked vertically.
   - Ensure smooth scroll behavior is enabled globally in `/app/src/styles/global.css`.
   - Expected outcome: a complete, scrollable single-page website with all sections connected and navigation working end-to-end.
