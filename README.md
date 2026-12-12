# Scale of the Universe

An interactive web app that shows where you sit in the universe. Enter your birthday, then zoom out from a single quark to the largest structures in the cosmos, 44 steps of ten, using your scroll wheel or finger.

## Features

- **Zoom journey:** scroll from the smallest particles to galaxies and cosmic structures, with a short description at each step
- **Auto zoom:** let the app take you through the journey on its own
- **Your numbers:** light-years travelled since your birth, distance Earth has carried you around the Sun, your heartbeats, and your share of the universe's age
- **Moon on your birthday:** the Moon phase and day of its cycle on the day you were born
- **3D view:** light-years, Earth's path around the Sun, the Moon, a heartbeat, and a spinning globe
- **Future mode:** travel forward in time and see ideas people are working on for the problems ahead
- **Save as image:** download your personal card to share
- **Two languages:** English and Urdu, including right-to-left layout

## Privacy

Each visitor's birthday is stored as a separate record. A saved birthday is never loaded automatically. If a saved one is found on the device, the app only offers it ("Continue with this" or "Not me"), so nobody sees another person's data.

## Tech stack

- **Frontend:** HTML, CSS and JavaScript in a single file, with [Three.js](https://threejs.org/) (r128) for 3D
- **Backend (optional):** Express and SQLite in `server.js`. Without it the app still works, but birthdays are not saved.

## Getting started

### Frontend only

Open `universe-zoom-with-backend.html` in your browser.

### With the backend

```bash
npm install
node server.js
```

Then open the address shown in the terminal (usually `http://localhost:3000`).

## Backend notes

If you run the backend, make sure that:

- record IDs are random (for example `crypto.randomUUID()`), not 1, 2, 3
- there is no route that lists all visitors
- the database file (`.db`) and any `.env` file are listed in `.gitignore`

## Project structure

```
.
├── universe-zoom-with-backend.html   # the app
├── server.js                         # optional backend
└── README.md
```

## License

Add a license of your choice, for example MIT.
