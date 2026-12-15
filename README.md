# Amazon Vine Tax & Savings Tracker (2026 Edition)

A single-file, offline-ready web app for Amazon Vine reviewers to track **Estimated Tax Value (ETV)**, import official Amazon Vine `.XLSX` / `.CSV` itemized reports, compare **Hobby Income (Schedule 1)** vs. **Self-Employed Business (Schedule C)** tax estimates, and plan tax savings deposits.

> **100% Private & Local:** No accounts, no servers, and no tracking. All imported reports, numbers, and settings stay strictly inside your own browser (`localStorage`).

---

## Features

* **Direct Amazon Vine Report Import (`.XLSX`, `.XLS`, `.CSV`)**
  * Drag and drop your official Amazon Vine Itemized Report straight from your Vine Account tab.
  * Automatically skips summary rows, detects headers, excludes canceled orders from your net taxable ETV, and deduplicates Order Numbers if you re-import an updated report later in the year.
  * Includes a built-in pure-JavaScript ZIP/XML spreadsheet parser so `.xlsx` imports work even with zero internet connection.
* **Hobby Income vs. Standard Schedule C Comparison**
  * **Hobby Income (Schedule 1):** Calculates ordinary federal and state income tax with **0% Self-Employment tax**.
  * **Schedule C (Business):** Unlocks lump-sum and itemized business expense tracking, calculates **15.3% Self-Employment tax** (with the $184,500 2026 OASDI wage cap and W-2 wage offset), applies the **50% Self-Employment tax deduction** to Adjusted Gross Income (AGI), and models the **20% Section 199A QBI deduction**.
  * **Side-by-Side Comparison:** Click between Hobby and Schedule C anytime to see how each filing approach affects your estimated tax bill.
* **2026 Federal Tax & Social Security Worksheet**
  * Pre-configured with **2026 IRS standard deductions** ($16,100 Single / Married Filing Separately, $32,200 Married Filing Jointly, $24,150 Head of Household) plus optional 65+/blind additional deductions.
  * Applies progressive **2026 federal tax brackets** (10% through 37%) and an editable state tax rate.
  * Includes the **IRS Publication 915 Social Security worksheet** so retirees and Social Security recipients can see how Vine ETV interacts with combined-income thresholds.
* **Tax Savings Fund & Monthly Target**
  * Log deposits into your dedicated tax savings bucket, track remaining balance owed, and see a monthly savings target calculated automatically against your chosen tax deadline (e.g., April 15, 2027).
* **Portable Backups**
  * Export or import full JSON backups or CSV ledgers anytime to move data between computers or keep local copies.

---

## How to Use

### Option 1: Run via GitHub Pages (Browser)
1. Open the live GitHub Pages URL for this repository in any modern browser (Chrome, Edge, Firefox, Safari).
2. Click **Load Sample Demo** if you want to preview the charts and calculations first, or jump straight into your own numbers.

### Option 2: Run Locally Offline
1. Download `index.html` from this repository.
2. Double-click `index.html` to open it directly in your browser. It runs completely offline with no installation required.

---

## Step-by-Step Workflow

1. **Set Your Filing Profile (Tab 1 — Filing Profile & Tax Math)**
   * Choose **Hobby Income** or **Standard Schedule C**.
   * Select your **2026 IRS Filing Status** (Single, Married Filing Jointly, Head of Household, or Married Filing Separately) and adjust your Standard Deduction, State Tax Rate, W-2/Other Income, or Social Security benefits if applicable.
2. **Import Your Vine ETV Report (Tab 2 — Vine ETV Ledger)**
   * Download your **Itemized Report** (`.xlsx` or `.csv`) from **Amazon Vine → Account → Download Itemized Report**.
   * Drag and drop the file onto the **Import Vine Report** box (or enter a quick YTD lump sum / individual items manually).
   * Canceled items are automatically flagged and excluded from your active ETV total.
3. **Add Business Expenses (Tab 3 — Schedule C Expenses, Optional)**
   * If modeling **Schedule C**, enter a lump-sum expense total or log itemized deductible expenses (e.g., dedicated testing supplies, photography equipment, shipping/storage).
4. **Track Your Tax Savings (Tab 4 — Tax Savings Fund)**
   * Record money set aside for taxes and set your target deadline to see how much to save per month to cover your estimated bill.

---

## Disclaimer

*This tool is an educational tax estimator and personal ledger built for Amazon Vine reviewers—it is not formal tax, legal, or accounting advice. IRS rules around hobby vs. business classification, fair market value adjustments, and state taxes depend on your individual circumstances. Always verify your final return with a qualified CPA, Enrolled Agent, or tax preparation software.*
