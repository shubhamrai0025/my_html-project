# CampusSpace

CampusSpace is a single-page campus room availability and booking prototype. It
helps students browse campus spaces, check room schedules, and submit booking
requests through a responsive web interface.

## Features

- Student account registration and sign-in demo
- Room catalogue with availability search and filters
- Room timetable and booking history
- Booking request review and room management in demo admin mode
- Browser-local persistence for demo accounts, rooms, and bookings

## Run locally

Open `index.html` in a modern browser, or serve this folder with a static web
server. For example, with the VS Code Live Server extension, open `index.html`
and choose **Open with Live Server**.

## Deployment

This is a static site with no build step or external runtime dependencies.
Deploy the project root to Vercel; `index.html` is the entry page.

## Prototype limitations

This project is a front-end academic demonstration, not a production booking
system. Accounts and booking data are stored in the current browser's
`localStorage`, so they are not shared across devices or users. The demo admin
view is not protected by a separate administrator login. Do not use real
passwords or sensitive information with this prototype.
