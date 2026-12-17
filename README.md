# Finance & Portfolio Tracker (₹)

A lightweight, serverless, and mobile-first **Personal Finance, Investment & Split Tracker** built with **HTML/CSS/JS**, **Chart.js**, **Google Sheets**, and **Google Apps Script**.

It runs 24/7 for free on GitHub Pages, works offline as an installable app (PWA) on both **Android** and **Windows PC**, and stores all your data safely inside your own private Google Sheet—protected by a personal **Secret PIN**.

---

## Features

- **6-Way Money Tracking (₹ INR):**
  - `Expense` — Daily spending (Food, Travel, Bills, Shopping, etc.)
  - `Income` — Active earnings (Pocket Money, Salary, Freelance)
  - `Invested` — Capital deployed into **Shares/Stocks**, **IPOs**, **Bonds**, **Mutual Funds**, or **Gold/FD** *(kept separate so investments don't inflate daily expenses)*
  - `Inv Return` — Dividends, bond interest, IPO listing gains, or stock sale profits
  - `To Receive` — Money lent or split owed to you by friends
  - `To Pay` — Money borrowed or owed to others
- **Auto-Filtered to Current Month:** Opens directly on the active month (`YYYY-MM`) with one-tap **Show All Time** filtering.
- **4 Live Interactive Charts:**
  - All Money Flows (Bar Chart)
  - Daily Expenses by Category (Doughnut Chart)
  - Investment Portfolio Breakdown (Doughnut Chart)
  - Payment Methods Used — Count & ₹ Volume (Pie Chart)
- **Private PIN Lock:** Every API request verifies your personal `SECRET_KEY` so no one else can read or edit your Google Sheet.
- **One-Tap Settle & CSV Export:** Settle pending friend splits in one tap and export filtered reports to CSV.
- **Installable PWA:** Add to your phone's home screen or Windows PC taskbar as a standalone app with instant `localStorage` caching.

---

## How Anyone Can Set This Up Personally (Free)

Follow these 4 steps to run your own completely private copy with your own Google Sheet and PIN.

### Step 1: Create Your Private Google Sheet

1. Go to [Google Sheets](https://sheets.google.com) and create a new spreadsheet named **`Expense Tracker`**.
2. Keep the bottom sheet tab named **`Sheet1`**.
3. In **Row 1**, add these exact 8 column headers:

| A | B | C | D | E | F | G | H |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| `ID` | `Date` | `Type` | `Category` | `Person` | `Amount` | `Payment` | `Note` |

*(Optional: Add a sample row in Row 2 using `YYYY-MM-DD` date format.)*

---

### Step 2: Add the Google Apps Script (`Code.gs`)

1. Inside your Google Sheet, click **Extensions > Apps Script**.
2. Delete any existing code and paste the script from `Code.gs` (or copy the script provided in this project).
3. On **line 2**, change `MY_SECRET_PIN` to your own private password/PIN:
   ```javascript
   const SECRET_KEY = "YOUR_PRIVATE_PIN";
