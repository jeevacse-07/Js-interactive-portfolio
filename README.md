# JS Interactive Portfolio

A personal portfolio page made interactive with plain JavaScript, plus a small Node.js backend that receives the contact form. Built as the **Week 3: Add JavaScript** internship project.

## Features

| Feature | What it does |
|---|---|
| Dark / light mode | A button toggles the theme and remembers the choice (localStorage). |
| Contact form check | Shows an error if the email is empty or wrong. The backend repeats the check. |
| Back to top | A button fades in after scrolling 300px and scrolls smoothly to the top. |

## Tech stack

- **Frontend:** HTML, CSS, vanilla JavaScript (no libraries)
- **Backend:** Node.js and Express

## Project structure

```
js-interactive-portfolio/
├── frontend/
│   ├── index.html      # page structure
│   ├── style.css       # styling and light/dark themes
│   └── script.js       # the 3 JavaScript features
├── backend/
│   ├── server.js       # Express server + POST /api/contact
│   └── package.json
├── docs/
│   ├── Week3_JavaScript_Report.docx
│   └── screenshots/    # each feature working
├── .gitignore
└── README.md
```

## How to run

You need [Node.js](https://nodejs.org/) 18 or newer.

```bash
cd backend
npm install
npm start
```

Then open <http://localhost:3000>. The server serves the frontend and the contact API together.

The frontend alone also works: open `frontend/index.html` in a browser. The dark mode and back-to-top features work, and the form is checked in the browser only.

## How the features work

1. **Dark / light mode:** a click event adds or removes a `dark` class on `<body>`. The CSS changes its colour variables when that class is present, and the choice is saved in `localStorage`.
2. **Contact form check:** on submit, the script stops the reload, trims the email and tests it against a pattern. If it is empty or invalid, an error message and red border are shown. Otherwise the form is sent to the backend with `fetch`.
3. **Back to top:** a scroll event listener checks `window.scrollY`. Past 300px a `visible` class shows the button, and clicking it calls `window.scrollTo` with smooth behaviour.

## API

`POST /api/contact` with JSON `{ "name": "", "email": "", "message": "" }`

| Status | Response |
|---|---|
| 200 | `{ "message": "Thanks! Your message has been received." }` (saved to `backend/messages.json`) |
| 400 | `{ "error": "..." }` when the email is empty or not valid |

## Screenshots

| Light | Dark |
|---|---|
| ![Light mode](docs/screenshots/1_light.png) | ![Dark mode](docs/screenshots/2_dark.png) |

| Empty email error | Wrong email error |
|---|---|
| ![Empty email](docs/screenshots/3_form_empty.png) | ![Wrong email](docs/screenshots/4_form_wrong.png) |

![Back to top button](docs/screenshots/5_backtotop.png)

## What I learned

Variables store data, functions hold reusable actions, and events decide when those actions run. Reference: [MDN JavaScript first steps](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/First_steps).

## License

MIT
