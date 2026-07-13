# Jays Dental Care — Premium Static Website

A complete responsive multi-page frontend website built with semantic HTML5, CSS3 and vanilla JavaScript.

## Project contents

- Home, About, Team, Facilities, Specialities, Gallery, Testimonials, Contact, Appointment, FAQ, Privacy, Terms and 404 pages.
- Ten individual speciality pages inside `/services`.
- Reusable navigation and footer injected through `js/main.js`.
- Responsive sticky glass navigation, desktop mega-dropdown and right-side mobile drawer.
- Gallery lightbox, testimonial auto-slider, counters, scroll animations and appointment form validation.
- 10 lightweight SVG placeholder images reused across the project.
- Uploaded official logo preserved in `/assets/logo` and an upscaled display copy included.

## How to run

Open `index.html` directly, or serve the folder with a simple local server:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Important pre-launch checklist

1. Replace SVG placeholder images with clinic-approved photography while keeping image filenames or updating the HTML paths.
2. Verify all treatment milestone numbers. Values marked with `*` in the homepage counter section are presentation placeholders because the current website did not expose verified numbers.
3. Add approved qualifications, specialities, biographies and real portraits for Dr Suganya Rathanaswamy, Dr Joyline Steffy, Dr Moulvi and Prof. Dr Bhuminathan.
4. Connect appointment and contact forms to a secure backend, CRM, email API or approved form service. The current static demo stores submissions only in the visitor’s browser `localStorage` and asks the patient to call for confirmation.
5. Replace social-media `#` links with official profile URLs.
6. Review Privacy Policy and Terms with legal/compliance advisers.
7. Confirm phone numbers, email, address and working hours before publishing.
8. Optimise final clinic photographs to WebP/AVIF and add accurate alt text.
9. Add canonical URLs, final Open Graph URLs, sitemap.xml, robots.txt and analytics consent only after the production domain is known.

## Content basis

Clinic address, phone numbers, email, working hours, facility names, team names, founder information, mission/vision themes, specialities and selected testimonial themes were adapted from the current Jays Dental Care website and professionally rewritten.

## Folder structure

```text
JaysDentalCare/
├── index.html
├── about.html
├── team.html
├── facilities.html
├── specialities.html
├── gallery.html
├── testimonials.html
├── contact.html
├── appointment.html
├── faq.html
├── privacy-policy.html
├── terms.html
├── 404.html
├── services/
├── css/
├── js/
└── assets/
```
