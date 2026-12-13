# Personal Notes Manager

A full-stack note-taking web application developed with **React, Vite, and Supabase**. Designed for speed and simplicity, it lets users register securely, log into their private workspace, and organize personal notes effortlessly.

## Key Capabilities

* **Account Registration & Login:** Secure email and password authentication powered by Supabase Auth.
* **Route Protection:** Ensures only logged-in users can view or modify the notes workspace.
* **Full CRUD Operations:** Easily compose new notes, modify existing entries, and delete clutter.
* **Persistent Sessions:** Automatically keeps users signed in across page reloads.
* **Interactive Feedback:** Real-time toast/alert notifications for actions like saving, updating, or signing out.
* **Secure Sign-Out:** Ends the active session cleanly and redirects back to the login screen.

## Directory Layout

```text
Notes-App/
├── public/
├── src/
│   ├── components/
│   ├── App.jsx
│   ├── index.css
│   ├── main.jsx
│   └── supabaseClient.js
├── .env
├── .gitignore
├── index.html
├── package.json
└── vite.config.js
```

## Local Development Guide

Follow these instructions to get a local copy running on your machine.

**1. Clone the repository**

```bash
git clone <repository-url>
```

**2. Enter the project folder**

```bash
cd Notes-App
```

**3. Install required packages**

```bash
npm install
```

**4. Set up environment variables**

Create a `.env` file in the root folder and add your Supabase API keys:

```env
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
```

**5. Launch the app**

```bash
npm run dev
```

Visit the local address shown in your terminal (typically `http://localhost:5173`) to view the app.

## Production Build

To bundle the application for production, run:

```bash
npm run build
```

## Hosting & Deployment

This project is ready for deployment on **Vercel**. Simply import your GitHub repository into Vercel and add `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` under the project's Environment Variables settings.

## About the Project

Built by **Aarush Sharma** ([@G5-0725](https://github.com/G5-0725)) to showcase modern React state management, protected routing, cloud database integration, and production deployment workflows.
