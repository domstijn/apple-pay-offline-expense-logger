# Offline Expense Logging via iOS Shortcuts (`Log Apple Pay Expense` & Siri)

Connect iOS Shortcuts directly to **[Flick - Expense Tracker](https://flick-expense-tracker.com/go/github-applepay)** (`SwiftData`, 100% offline, *Data Not Collected*) or plain CSV without Plaid, Open Banking logins, or cloud servers.

---

### 1. Physical Tap-to-Pay (`Wallet Transaction` Trigger)
1. Open Apple **Shortcuts** → **Automation** → **+**.
2. Select **Transaction** → choose your Apple Pay cards → select **Run Immediately**.
3. Tap **New Blank Automation**.
4. **If logging to Flick:**
   - Add **Log Apple Pay Expense** (`Flick`).
   - Map **Amount** → `Shortcut Input (Amount)` and **Merchant Name** → `Shortcut Input (Merchant)`.
   - Optionally select a **Category** (regional Apple Wallet `Transaction` availability varies by bank).
5. **If logging to CSV / Apple Numbers:**
   - Add **Format Date** (`yyyy-MM-dd HH:mm`) → **Text** (`Date,Merchant,Amount`) → **Append to File** (iCloud Drive `expenses.csv`).

### 2. Hands-Free Voice Logging (`Log an Expense`)
1. Open Apple **Shortcuts** → **+** → search for **Flick** → select **Log an Expense**.
2. Rename the Shortcut to a phrase you want to say to Siri (e.g., *"Log my lunch"*).
3. Say it to Siri hands-free — Siri uses Flick's dynamic categories automatically.

---

## Companion Guide & Free Browser Tools (Zero Uploads)
- [Apple Pay & Siri Shortcuts Guide](https://flick-expense-tracker.com/apple-pay-expense-tracker/)
- [Offline Monthly Budget Sankey Maker](https://flick-expense-tracker.com/tools/sankey-budget-maker/)
- [Budget App 10-Year Cost + 7% ETF Opportunity Calculator](https://flick-expense-tracker.com/tools/budget-app-cost-calculator/)
- [Yearly Sinking Fund & Daily Safe-to-Spend Planner](https://flick-expense-tracker.com/tools/sinking-fund-planner/)

## License
MIT
