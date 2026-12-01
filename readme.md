# Online Test Portal

A lightweight, JSON-driven online test portal built with HTML, CSS, and vanilla JavaScript. It uses a login page (`index.html`) and a single universal test runner (`exam.html`) that dynamically loads each student's assigned test paper from JSON files mapped in `users.json`.

## Features

- **Student Login (`index.html`):** Authenticates students using their full name and password from `users.json` and loads their assigned test file.
- **Universal Test Runner (`exam.html`):** Works for all students without needing separate HTML files per student.
- **MCQ & Subjective Modes:** Supports multiple-choice tests (with automatic scoring and detailed answer review) as well as subjective tests (with a countdown timer and post-test answer sheet photo instructions).
- **Countdown Timer & Question Palette:** Tracks remaining time, shows question status, and lets students jump between questions.
- **Adjustable Screen Size (`A-` / `A+` / `Reset`):** Allows students to scale the interface comfortably during the exam.
- **Git & Vercel Friendly:** Update `.json` files locally and push to GitHub to automatically update a deployed Vercel site.

## Project Structure

```text
exam-portal/
├── index.html      # Student login screen and UI size controls
├── exam.html       # Universal exam screen, timer, palette, and result review
├── users.json      # Student credentials and test JSON file mapping
├── ram.json        # Sample test paper JSON
└── README.md       # Project documentation
```

## Run Locally

Because the portal fetches `.json` files, serve the folder using a local web server rather than opening `index.html` directly via `file://`:

```bash
cd exam-portal
python3 -m http.server 8009
```

Then open `http://localhost:8009/index.html` in your browser.

## Push to Your Own GitHub Repository

1. Create a new empty repository on GitHub (for example, `https://github.com/<your-username>/exam-portal.git`).
2. Inside the `exam-portal` folder, run:

```bash
git init
git add .
git commit -m "Initial commit: online test portal"
git branch -M main
git remote add origin https://github.com/<your-username>/exam-portal.git
git push -u origin main
```

## Deploy on Vercel

1. Go to [Vercel](https://vercel.com) and sign in with your GitHub account.
2. Click **Add New...** -> **Project** and import your `exam-portal` repository.
3. Keep the default settings (no build command is needed for static HTML/CSS/JS) and click **Deploy**.
4. Whenever you update test papers or user credentials locally, push to GitHub to update your live Vercel deployment:

```bash
git add .
git commit -m "Update tests or users"
git push
```

## Adding Students and Test Papers

### 1. Create a Test JSON File

Create a JSON file (such as `ananya.json`) with `"type"` set to `"mcq"` or `"subjective"`:

```json
{
  "title": "Sample Assessment",
  "type": "mcq",
  "durationMinutes": 20,
  "instructions": [
    "Do not close or refresh the browser tab during the test.",
    "The test submits automatically when the timer reaches zero."
  ],
  "questions": [
    {
      "q": "Which protocol is used to load web pages?",
      "options": ["FTP", "HTTP", "SMTP", "SSH"],
      "answer": "HTTP"
    }
  ]
}
```

### 2. Map the Student in `users.json`

Add the student's `fullName`, `password`, and `testFile` in `users.json`:

```json
[
  {
    "fullName": "Ram Kumar",
    "password": "ram@2026",
    "testFile": "ram.json"
  },
  {
    "fullName": "Ananya Verma",
    "password": "ananya@99",
    "testFile": "ananya.json"
  }
]
```

To assign the same test to multiple students, point both entries in `users.json` to the same JSON file name.