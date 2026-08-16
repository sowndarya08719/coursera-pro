# Little Lemon — Front-End Developer Capstone

A responsive restaurant website for **Little Lemon**, a family-owned
Mediterranean restaurant, with a fully validated table-reservation flow.
Built with React (Vite), React Router, and Vitest + React Testing Library.

## Features

- **Home page** — nav bar, hero with call-to-action, specials/menu section,
  testimonials, and an about section, all in semantic HTML.
- **Booking page** — a reservation form (name, email, date, time, guests,
  occasion) with full client-side validation, accessible error messages,
  and a `min` date so past dates can't be selected.
- **Confirmation page** — shown after a successful booking, summarizing
  what was reserved.
- **Responsive layout** — works down to small mobile widths using CSS
  media queries; no CSS framework required.
- **Unit tests** — cover rendering, required fields, validation errors, and
  a full valid submission.

## Tech stack

| Tool | Purpose |
|---|---|
| React 19 | UI |
| Vite | Dev server & build |
| React Router v6 | Client-side routing |
| Vitest + React Testing Library | Unit tests |

## Project structure

```
src/
├── components/
│   ├── Navbar.jsx / Navbar.css
│   ├── Hero.jsx / Hero.css
│   ├── Specials.jsx / Specials.css
│   ├── Testimonials.jsx / Testimonials.css
│   ├── About.jsx / About.css
│   ├── Footer.jsx / Footer.css
│   └── BookingForm.jsx / BookingForm.css
├── pages/
│   ├── Home.jsx
│   ├── BookingPage.jsx / BookingPage.css
│   └── ConfirmedBooking.jsx / ConfirmedBooking.css
├── tests/
│   ├── setupTests.js
│   └── BookingForm.test.jsx
├── App.jsx
├── main.jsx
└── index.css
```

## Getting started (Windows / VS Code)

Requires [Node.js](https://nodejs.org/) 18 or newer.

```bash
# 1. Install dependencies
npm install

# 2. Start the dev server
npm run dev
```

Vite will print a local URL (typically `http://localhost:5173`) — open it
in your browser. The app hot-reloads as you edit files.

### Available scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the local dev server |
| `npm run build` | Build a production bundle into `dist/` |
| `npm run preview` | Preview the production build locally |
| `npm test` | Run the unit test suite once |
| `npm run test:watch` | Run tests in watch mode |
| `npm run lint` | Lint the source with oxlint |

## Routes

| Path | Page |
|---|---|
| `/` | Home |
| `/booking` | Reservation form |
| `/booking-confirmed` | Confirmation (reached after a successful booking) |

## Booking form validation

- All fields except "Special requests" are required.
- Email must match a standard `name@domain.tld` pattern.
- The date field uses `min` (today's date) so the native picker can't go
  into the past, and this is re-checked in JavaScript on blur/submit.
- Guests must be a whole number between 1 and 10.
- Errors are shown inline under each field with `role="alert"`, and
  invalid fields are marked with `aria-invalid` / `aria-describedby` so
  screen readers announce them.
- The form only calls its `onSubmit` handler — and only then redirects to
  the confirmation page — once every field passes validation.

## Testing

```bash
npm test
```

`src/tests/BookingForm.test.jsx` covers:

1. The form renders with all expected fields and the submit button.
2. Required fields are marked `required`.
3. Submitting an empty form shows validation errors and does not call
   `onSubmit`.
4. A past date is rejected with an inline error.
5. A fully valid submission calls `onSubmit` with the entered data and
   resets the form.

## Deploying / submitting

```bash
npm run build
```

This outputs a static site to `dist/`, which can be deployed to any static
host (Netlify, Vercel, GitHub Pages, etc.).

To push this project to GitHub:

```bash
git init
git add .
git commit -m "Little Lemon capstone project"
git branch -M main
git remote add origin <your-repo-url>
git push -u origin main
```

`node_modules/` and `dist/` are already excluded via `.gitignore`.
