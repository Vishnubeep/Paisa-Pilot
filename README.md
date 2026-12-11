# PaisaPilot — Personal Finance Tracker

PaisaPilot is a browser-based personal finance and budget tracking application. It helps users record income and expenses, organize spending into categories, track monthly budgets, monitor savings goals, and review simple spending insights.

## Features

- **Overview dashboard:** Displays all-time net balance, selected-month income and spending, saving rate, six-month spending chart, category totals, and recent activity.
- **Money activity:** Add, search, filter, edit, delete, and export transaction records.
- **Budget planner:** Set monthly limits for expense categories and view progress.
- **Budget alerts:** Side notifications appear when category spending reaches 50%, 80%, and 100% of its limit.
- **Savings goals:** Create targets, update saved amounts, and view progress.
- **Smart insights:** Rule-based observations based on recorded spending and budgets.
- **CSV import:** Import transaction rows, preview them, review suggested categories, and skip possible duplicates.
- **Bank / UPI SMS parsing:** Paste transaction messages to extract likely amount, merchant, date, and debit/credit direction. Review parsed entries before importing.
- **Keyword-based auto-categorization:** Suggests categories from transaction descriptions and remembers user corrections in the current browser.
- **CSV export:** Download transactions for backup or spreadsheet use.

## Technology

HTML, CSS, JavaScript, browser LocalStorage, CSV, and JSON.

## Run locally

1. Clone or download this repository.
2. Open `index.html` in Google Chrome, Microsoft Edge, or another modern browser.
3. Add a transaction or import a sample CSV.

No package installation, Python setup, backend server, or database configuration is required.

## Data storage and privacy

Transactions, budgets, goals, and learned category corrections are stored in the current browser using LocalStorage. The application does not upload data to a server or connect to bank accounts. Data is not automatically synced between browsers or devices. Clearing browser site data can remove locally stored information.

Use sample or masked financial data. Never paste OTPs, PINs, passwords, or full account numbers.

## Project scope

PaisaPilot is a frontend prototype for personal expense tracking and budget awareness. SMS parsing and category suggestions use heuristic rules and should be checked by the user before importing. Smart Insights are rule-based; the project does not use an AI model or direct bank integration.
