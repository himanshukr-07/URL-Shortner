# URL Shortener

A URL shortener web application built with **Node.js**, **Express**, **MongoDB (Mongoose)**, and **EJS**. Users can create short links, monitor click counts, manage links, and sign up or log in using an MVC-structured codebase.

## Features

- **Shorten URLs:** Generate short links (`http://localhost:8001/url/<shortId>`) from long destination URLs.
- **Click Analytics:** Track total visits per short link and view click counts in a clean table.
- **User Authentication:** Sign up (`Create an Account`) and log in (`Welcome Back`) views with navigation between both screens.
- **Server-Rendered UI:** Responsive EJS views (`home.ejs`, `signup.ejs`, `login.ejs`) served on `http://localhost:8001`.
- **Modular MVC Structure:** Separate folders for `controllers`, `middlewares`, `models`, `routes`, `service`, and `views`.

## Screenshots

### Home & URL Dashboard (`localhost:8001`)
![URL Shortener Home Page](screenshots/Screenshot%202026-12-02%20220317.png)

### Sign Up Page (`localhost:8001/signup`)
![Sign Up Page](screenshots/Screenshot%202026-12-02%20220335.png)

### Login Page (`localhost:8001/login`)
![Login Page](screenshots/Screenshot%202026-12-02%20220347.png)

## Tech Stack

- **Runtime:** Node.js
- **Framework:** Express
- **Database:** MongoDB with Mongoose
- **Templating Engine:** EJS

## Project Structure

```text
├── controllers/
│   ├── url.js
│   └── user.js
├── middlewares/
│   └── auth.js
├── models/
│   ├── url.js
│   └── user.js
├── routes/
│   ├── staticrouter.js
│   ├── url.js
│   └── user.js
├── screenshots/
│   ├── Screenshot 2026-12-02 220317.png
│   ├── Screenshot 2026-12-02 220335.png
│   └── Screenshot 2026-12-02 220347.png
├── service/
│   └── auth.js
├── views/
│   ├── home.ejs
│   ├── login.ejs
│   └── signup.ejs
├── .gitignore
├── connect.js
├── index.js
├── package.json
├── package-lock.json
└── README.md
```

## Getting Started

### 1. Clone the repository & install dependencies

```bash
git clone <your-repo-url>
cd <your-project-folder>
npm install
```

### 2. Configure MongoDB & environment variables

Ensure MongoDB is running or configure your connection string in `connect.js` (ideally via a `.env` file loaded with `dotenv`).

### 3. Start the server

```bash
npm start
```
*(Or `npm run dev` / `node index.js` depending on the scripts in your `package.json`.)*

Open `http://localhost:8001` in your browser to view the app.

## How It Works

- **UI & Auth Pages (`routes/staticrouter.js`, `views/`):** Renders `home.ejs`, `signup.ejs`, and `login.ejs`.
- **URL Shortening & Redirects (`routes/url.js`, `controllers/url.js`):** Handles creating short IDs, redirecting visitors to the target URL, recording visit history, and deleting URLs.
- **User Accounts & Auth (`routes/user.js`, `controllers/user.js`, `middlewares/auth.js`, `service/auth.js`):** Manages user registration, sign-in, and session/auth checks.

## License

This project is open source and available under the [MIT License](LICENSE).