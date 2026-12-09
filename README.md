<p align="center">
  <img src="docs/banner.png" alt="Ease Bank – a modern banking landing page" width="100%" />
</p>

<h1 align="center">Ease Bank</h1>

<p align="center">
  A modern, fully responsive banking landing page built with <b>React 19</b>, <b>Vite</b> and <b>Tailwind CSS</b>.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white" alt="React" />
  <img src="https://img.shields.io/badge/Vite-5-646CFF?logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
</p>

---

## 📖 About

Ease Bank is a single-page marketing site for a fictional digital bank. It shows how to build a polished,
responsive landing page from small, reusable React components, with all text and numbers kept in one
constants file so the content is easy to change.

## ✨ Features

- **Hero section** with a bold headline, promo badge and a "Get Started" call-to-action
- **Stats bar** – active users, trusted companies and transaction volume
- **Feature cards** – Rewards, 100% Secured and Balance Transfer
- **Card deal & billing sections** with illustrations and app-store buttons
- **Testimonials** and a **partner logo** strip
- **Call-to-action banner** and a multi-column **footer** with social links
- **Responsive navbar** with a mobile hamburger menu
- Dark theme with gradient accents, built entirely with Tailwind utility classes

## 🛠️ Tech Stack

| Layer       | Technology                      |
| ----------- | ------------------------------- |
| UI library  | React 19                        |
| Build tool  | Vite 5                          |
| Styling     | Tailwind CSS 3, PostCSS         |
| Linting     | ESLint 9                        |

## 📂 Project Structure

```
Ease-Bank/
└── bank_modern-app/
    ├── index.html
    ├── tailwind.config.js
    ├── vite.config.js
    └── src/
        ├── App.jsx            # Page layout – stacks all sections
        ├── style.js           # Shared Tailwind class groups
        ├── constants/
        │   └── index.js       # All text, stats, links and feature data
        ├── assets/            # Images, icons and logos
        └── components/
            ├── Navbar.jsx
            ├── Hero.jsx
            ├── Stats.jsx
            ├── Business.jsx
            ├── CardDeal.jsx
            ├── Billing.jsx
            ├── Testimonials.jsx
            ├── FeedbackCard.jsx
            ├── Clients.jsx
            ├── CTA.jsx
            ├── Button.jsx
            ├── GetStarted.jsx
            └── Footer.jsx
```

## 🚀 Getting Started

**Prerequisites:** Node.js 18 or newer and npm.

```bash
# 1. Clone the repository
git clone https://github.com/pranit9604/Ease-Bank.git
cd Ease-Bank/bank_modern-app

# 2. Install dependencies
npm install

# 3. Start the dev server
npm run dev
```

Open **http://localhost:5173** in your browser.

### Available scripts

| Command           | What it does                                |
| ----------------- | ------------------------------------------- |
| `npm run dev`     | Start the Vite dev server with hot reload   |
| `npm run build`   | Build an optimised production bundle        |
| `npm run preview` | Preview the production build locally        |
| `npm run lint`    | Run ESLint                                  |

## ✏️ Customising the Content

All copy lives in `src/constants/index.js` – nav links, features, testimonials, stats and footer links.
Edit that file to rebrand the page without touching any component code.

## 👤 Author

**Pranit Kakan** – [@pranit9604](https://github.com/pranit9604)

If you like this project, please give it a ⭐!
