# 💪 FitLog — Workout Library

> Train with intent. Log every set.

![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=nextdotjs)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-38BDF8?logo=tailwindcss&logoColor=white)
![Vercel](https://img.shields.io/badge/Deployed_on-Vercel-black?logo=vercel)

## 🌐 Live Links

| | Link |
|---|---|
| 🚀 Live Site | https://b14-a6-fit-log-umber.vercel.app |
| 🖥️ Repository | https://github.com/mdimranuddin/fit-log |
| 🔌 API (all workouts) | https://api.api-store.workers.dev/api/fitlog |
| 🔌 API (single workout) | https://api.api-store.workers.dev/api/fitlog/:id <br> Example: https://api.api-store.workers.dev/api/fitlog/1 |

## 🎯 Purpose

FitLog is a dark, no-nonsense gym companion. Pick a lift from the workout library, lock it into today's plan, save others for later, and watch the day's exercises, minutes and calories add up.

## ✨ Key Features

- 📚 **Workout library:** 12 workouts in a responsive grid with image, muscle tags, equipment, duration, calories and rating
- ↕️ **Sort dropdown:** sort the library by Duration, Calories or Rating
- 🔎 **Workout detail page:** two-column layout with key specs table and step-by-step instructions
- ➕ **Today's Plan:** add up to 5 workouts; the Plan badge in the navbar updates instantly
- 🔖 **Save for later:** keep workouts in a separate Saved tab; the Saved badge updates instantly
- 📊 **Live metrics:** Exercises, Minutes and Calories totals update as you add or remove workouts
- ✅ **Mark as Done and ❌ Remove:** manage each planned workout, with toast messages
- 💾 **Saved after reload:** plan and saved lists stay in the browser using localStorage
- ⏳ **Loading spinner** while workouts are fetched from the API
- 🚫 **Custom 404 page** for unknown routes
- 📱 **Responsive design:** mobile, tablet and desktop, with a hamburger menu on small screens

## 🧭 Pages

| Route | Page |
|---|---|
| `/` | Hero banner and workout library with sort dropdown |
| `/workout/[id]` | Workout details, specs, instructions, Add to plan and Save buttons |
| `/my-plan` | Metrics, Today's Plan and Saved tabs |
| any other route | Custom 404 page |

## 🛠️ Tech Stack

| Area | Technology |
|---|---|
| Framework | Next.js 16 (App Router) |
| UI | React 19 |
| Styling | Tailwind CSS 4, inline styles, Oswald and Inter fonts (Google Fonts) |
| State | React Context API (`PlanContext`) |
| Storage | Browser localStorage |
| Notifications | react-hot-toast |
| Data | REST API (fetch) |
| Hosting | Vercel |

## 📦 npm Packages Used

| Package | Purpose |
|---|---|
| `next` | React framework with App Router |
| `react` and `react-dom` | UI library |
| `react-hot-toast` | Toast notifications |
| `tailwindcss` and `@tailwindcss/postcss` | Styling |
| `eslint` and `eslint-config-next` | Code linting |

## 🔑 Environment Variables

None. The project does not need a `.env` file.

## 🚀 Run Locally

~~~bash
git clone https://github.com/mdimranuddin/fit-log.git
cd fit-log
npm install
npm run dev
~~~

Open http://localhost:3000 in your browser.

## 🗂️ Project Structure

~~~
fit-log/
├── app/
│   ├── layout.js            root layout, navbar, footer, toaster
│   ├── page.js              home page (hero and library)
│   ├── not-found.js         404 page
│   ├── globals.css          global styles and fonts
│   ├── workout/[id]/page.js workout detail page
│   └── my-plan/page.js      My Plan page
├── components/
│   ├── Navbar.jsx           navbar with Plan and Saved badges
│   └── Footer.jsx           footer
├── context/
│   └── PlanContext.jsx      plan and saved state with localStorage
├── public/
│   ├── banner.png           hero image
│   └── logo.png             brand logo
└── next.config.mjs          remote image settings
~~~

## 👨‍💻 Author

**Mohammad Imran Uddin**                           

🐙 [GitHub](https://github.com/mdimranuddin) · 💼 [LinkedIn](https://www.linkedin.com/in/mohammadimranuddin) · 🌐 [Portfolio](https://mdimranuddin.vercel.app)
