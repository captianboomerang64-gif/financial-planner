# 👛 Pocket Planner Pro

> **Smart financial tracking made simple and fully customizable.**

Pocket Planner Pro is a feature-rich, single-page personal finance web application designed to help you manage your wealth, monitor daily spending, track investments, and plan for your financial future—with a responsive UI and local browser storage.

---

## 📸 Preview

![Pocket Planner Dashboard Login Screen]<img width="1366" height="667" alt="Screen Shot 2026-10-12 at 17 54 15-fullpage" src="https://github.com/user-attachments/assets/03f5d562-e08b-4615-a2d1-1c32170370ed" />
<img width="1342" height="938" alt="Screen Shot 2026-10-12 at 18 03 10-fullpage" src="https://github.com/user-attachments/assets/9bf797ea-a974-4f90-8c00-3d5febaebfec" />


---

## ✨ Key Features

* **Local Account Lock**: Username and PIN sign-in with salted PIN hashing and failed-attempt throttling. This is a browser-side lock, not server-side authentication or row-level security.
* **Comprehensive Dashboard**: Real-time overview of total balance, income, expenses, and quick budget tracking.
* **Transaction Management**: Easily add, edit, categorize, and search income and expense records with custom date selection.
* **Interactive Calendar View**: Visual day-by-day breakdown of cash flows, recurring expenses, and active goals.
* **Advanced Analytics**: Clean data visualisations powered by **Chart.js** to monitor spending patterns.
* **Investment Portfolio**: Track stocks, crypto, bonds, real estate, and mutual funds with profit/loss metrics.
* **Savings Goals**: Set target amounts, track progress visually, and contribute funds dynamically.
* **Subscriptions & Monthly EMIs**: Keep tabs on recurring bills, streaming services, and active loan schedules.
* **Bank Accounts**: Manage multiple bank accounts, checking/savings balances, and account-specific ledgers.
* **Project Timeline**: Plan project dates, milestones, and progress.
* **AI Assistant**: Optionally connect an OpenAI, Gemini, or Anthropic API key for planner analysis and confirmed local updates. Dashboard context is sent to the selected provider only after consent.
* **Customization & Themes**: 
  * Light, Dark, and System theme synchronization.
  * Fully customizable background gradients, color schemes, card tones, and navigation accents.
  * Preset quick themes (Cosmic, Sunset, Ocean, Forest, Cyberpunk, etc.).
* **PDF Reporting**: Export clean summary PDF reports using **jsPDF**

---

## 🛠️ Built With

* **HTML5** & **CSS3** (with CSS Variables & Flexbox/Grid Layouts)
* **JavaScript (ES6+)**
* **Chart.js** (for graphical analytics)
* **jsPDF** & **jsPDF-AutoTable** (for PDF report generation)
* **Font Awesome 6.5.1** (for icons)
* **Google Fonts (Inter)**
* **Dicebear API** (for dynamic avatar generation)

---

## 🚀 Getting Started

This is a client-side web application built with vanilla web technologies. No build step is required.

### Prerequisites
All you need is a modern web browser (Chrome, Firefox, Edge, or Safari).

### Run Locally

1. **Clone the repository:**
   ```bash
   git clone https://github.com/captianboomerang64-gif/financial-planner.git
   cd financial-planner
   ```
2. **Start a local web server** (required for service workers and app installation):
   ```bash
   python3 -m http.server 8000
   ```
3. Open `http://localhost:8000` in a modern browser.

### Install as an App

Serve the site over HTTPS or from `localhost`, then use **Install app** in a supported browser or the browser's **Add to Home Screen** option. The service worker caches the app shell for offline launch. Provider-backed AI features and external libraries still require internet access.

### Publish with GitHub Pages

In the repository's **Settings → Pages**, choose **Deploy from a branch**, select `main` and the `/ (root)` folder, then save. Once the site is published over HTTPS, open its URL and use the install option in the browser.

### Repository Structure

* `index.html` — Main application, layout, styling, and client-side logic
* `manifest.webmanifest` — Installable-app metadata
* `service-worker.js` — Offline app-shell cache
* `icons/` — App launcher icons
* `old-index.html` — Legacy version archive
* `testing.html` — Experimental UI playground

## 🔒 Privacy & Data Storage

Planner data is stored in this browser's `localStorage` (`pp_pro_data`). This storage is not encrypted, and the local PIN lock does not prevent someone with access to the browser profile from inspecting or changing the data. There is no server-side user isolation or row-level security.

The AI assistant is optional. When enabled with explicit consent, it sends planner context and your message directly to the chosen AI provider. AI provider terms, retention policies, and usage charges apply. API keys and chat history are kept in the current page session and are not saved to the app's local storage. Do not enter bank passwords, payment credentials, or other secrets.
