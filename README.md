# 👛 Pocket Planner Pro

> **Plan your finances, track your goals, and keep your projects moving.**

Pocket Planner Pro is a responsive, single-page personal finance planner. It brings everyday money tracking, financial planning, project timelines, and optional AI assistance together in one installable web app. Planner data is stored locally in your browser.

## 📷 App screenshots

A look at Pocket Planner's interface:

| Dashboard overview | Planner interface |
| --- | --- |
| ![Pocket Planner dashboard screen](https://github.com/user-attachments/assets/03f5d562-e08b-4615-a2d1-1c32170370ed) | ![Pocket Planner interface screen](https://github.com/user-attachments/assets/9bf797ea-a974-4f90-8c00-3d5febaebfec) |

---

## ✨ Features

### Money management
- **Dashboard:** See balances, income, expenses, and budget progress at a glance.
- **Transactions:** Add, edit, categorize, filter, and search income and expenses, with custom dates and configurable income/expense colors.
- **Calendar:** Review day-by-day cash flow, recurring expenses, goals, and planner events.
- **Analytics:** Explore spending patterns and financial summaries with Chart.js visualizations.
- **Investments:** Track stocks, crypto, bonds, real estate, and mutual funds with portfolio and profit/loss metrics. Holdings are user-managed; live market data and broker/MCP connections are not included.
- **Goals, subscriptions, and EMIs:** Track savings targets, recurring bills, and monthly loan payments.
- **Bank accounts and folders:** Organize account balances, account-specific ledgers, and planner records.

### Projects and personalization
- **Interactive project timeline:** View project schedules, milestones, progress, and data markers in a responsive Gantt-style timeline.
- **Appearance:** Choose light, dark, or system mode; customize backgrounds, colors, and presets. Background suggestions update the surrounding interface palette, including cards and navigation.
- **Responsive interface:** Navigate the planner on desktop, tablet, and mobile, with interactive controls and polished transitions.
- **PDF reports:** Export financial summaries using jsPDF.

### Optional AI assistant

Connect an OpenAI, Gemini, or Anthropic API key to ask questions about planner data, including transaction history, calendar, analytics, investments, goals, subscriptions, EMIs, bank accounts, projects, and folders. The assistant can prepare supported planner changes, such as adding calendar events. Review and confirm proposed actions before they are applied to local planner data. Provider requests require internet access; provider terms, retention policies, and usage charges may apply.

---

## 🖥️ Built with

- HTML5, CSS3, and vanilla JavaScript (ES6+)
- Chart.js for analytics
- jsPDF and jsPDF-AutoTable for reports
- Font Awesome icons and Inter typography

---

## 🚀 Run locally

No build step is required. Use a modern browser and a local web server (needed for service-worker features):

```bash
git clone https://github.com/captianboomerang64-gif/financial-planner.git
cd financial-planner
python3 -m http.server 8000
```

Open <http://localhost:8000>.

### Install and offline use

Serve the app over HTTPS or from `localhost`, then use the browser's **Install app** or **Add to Home Screen** option. The service worker caches the app shell for offline launch. AI and externally hosted libraries or services may still need an internet connection. The app detects installed state and hides the install prompt when appropriate.

### Publish with GitHub Pages

In **Settings → Pages**, choose **Deploy from a branch**, select `main` and the `/ (root)` folder, then save. Once published over HTTPS, open the site and install it through your browser.

### Main files

- `index.html` — Application UI, styling, and client-side logic
- `manifest.webmanifest` — Installable-app metadata
- `service-worker.js` — Offline app-shell cache
- `icons/` — App launcher icons
- `old-index.html` — Legacy version archive
- `testing.html` — Experimental UI playground

---

## 🔒 Privacy and security notes

Planner records are stored in the browser's `localStorage` (`pp_pro_data`). This data is not encrypted. The username/PIN lock uses browser-side PIN hashing and failed-attempt throttling, but it is not server-side authentication, data encryption, or row-level security. Anyone with access to the browser profile may be able to inspect or modify locally stored data. This app does not provide server-side user isolation.

The AI assistant is optional and requires your consent before planner context is shared with the selected provider. API keys and chat history are kept in the current page session rather than the app's local storage. Do not enter bank passwords, payment credentials, or other secrets.
