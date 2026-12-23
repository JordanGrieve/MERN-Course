# MERN course projects

Nine projects, most of them full-stack, that I built while following courses and tutorials, from July 2025 to
January 2026. Most use MongoDB, Express, React and Node.js. A few swap a part out to try
something else. For what I build now, see [my profile](https://github.com/JordanGrieve).

| Project | What it is | Built with |
| --- | --- | --- |
| `01_MERN-Crash-Course` | A product shop: add, edit and delete items. You need to refresh the page after adding or deleting | Express, MongoDB, React, Chakra UI, Zustand |
| `02_Chat-App` | A live chat app with accounts and picture messages | Socket.IO, Express, MongoDB, React, Cloudinary |
| `03-Admin-Dashboard` | A shop admin dashboard with sample data. Also in [its own repo](https://github.com/JordanGrieve/03-Admin-Dashboard) | React, Recharts, Tailwind CSS |
| `04-Expenses-Tracker` | Track what you spend, save and invest, with a chart | GraphQL (Apollo), Express, MongoDB, React, Passport |
| `05_GraphQL-Crash-Course` | Manage clients and their projects | GraphQL, Express, MongoDB, React |
| `06_react-note-taking-app` | Notes in Markdown, with tags and a filter. Broken: it crashes when it loads | React, TypeScript, Bootstrap |
| `07_best-friend-app` | A list of friends you can add, edit and delete | Flask, SQLite, React, Chakra UI |
| `08_spotify-clone` | A music app. Unfinished: the API partly works (the admin routes fail) and the screens are mostly empty | Express, MongoDB, React, TypeScript, Clerk |
| `09_stackoverflow` | A question and answer site. Unfinished: the home page is still the Next.js starter | Next.js, Appwrite, Zustand |

## Run one

You need Node.js 20.19 or newer in the 20 series, or 22.12 or newer. Each project is
separate. The ones with a server need two terminals, one for the server and
one for the web page. Install the packages in each folder before you start it.

| Project | Server | Web page |
| --- | --- | --- |
| `01_MERN-Crash-Course` | `npm run dev` in the project folder | `npm run dev` in `frontend` |
| `02_Chat-App` | `npm run dev` in `backend` | `npm run dev` in `frontend` |
| `03-Admin-Dashboard` | None | `npm run dev` |
| `04-Expenses-Tracker` | `npm run dev` in the project folder | `npm run dev` in `frontend` |
| `05_GraphQL-Crash-Course` | `npm run dev` in the project folder | `npm start` in `client` |
| `06_react-note-taking-app` | None | `npm run dev` |
| `07_best-friend-app` | `python app.py` in `backend`, after `pip install flask flask-sqlalchemy flask-cors` | `npm run dev` in `frontend` |
| `08_spotify-clone` | `npm run dev` in `backend` | `npm run dev` in `frontend` |
| `09_stackoverflow` | None | `npm run dev` |

On Linux, `01` won't load until you rename `frontend/src/components/Navbar.jsx` to
`NavBar.jsx`.

The settings go in a `.env` file, which isn't included. Put it in the folder you start the
server from:

| Project | Settings |
| --- | --- |
| `01_MERN-Crash-Course` | `MONGO_URL` |
| `02_Chat-App` | `MONGODB_URI`, `PORT=5001`, `JWT_SECRET`, `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` |
| `04-Expenses-Tracker` | `MONGODB_URI`, `SESSION_SECRET` |
| `05_GraphQL-Crash-Course` | `MONGODB_URI` |
| `08_spotify-clone` | In `backend`: `MONGODB_URL`, `ADMIN_EMAIL`, `CLERK_PUBLISHABLE_KEY`, `CLERK_SECRET_KEY` and the three `CLOUDINARY_` settings. In `frontend`: `VITE_CLERK_PUBLISHABLE_KEY` |
| `09_stackoverflow` | `NEXT_PUBLIC_APPWRITE_HOST_URL`, `NEXT_PUBLIC_APPWRITE_PROJECT_ID`, `APPWRITE_API_KEY` |

`npm run build` fails on type errors in `06_react-note-taking-app` and the `08_spotify-clone`
front end. Both dev servers still start, but `06` crashes in the browser.
