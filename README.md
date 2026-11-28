# Apple Pay Offline Expense Logger (iOS Shortcuts)

Auto-log **every** Apple Pay purchase — both **in-store tap-to-pay** and **online / in-app Apple Pay orders** — 100% offline on iPhone without Plaid, Open Banking logins, or cloud servers.

Works with **Apple Numbers / CSV** or zero-tap into **[Flick - Expense Tracker](https://flick-expense-tracker.com/go/github-applepay)** (`SwiftData`, 100% offline, *Data Not Collected*).

---

## Why Two Triggers?
Apple Wallet's native **Transaction** automation trigger fires reliably for physical tap-to-pay terminals, **but skips many in-app and Safari Apple Pay orders** (Uber, Amazon, Bol.com, food delivery). Pairing both triggers closes the gap completely:

### 1. Physical Tap-to-Pay (`Wallet Transaction` Trigger)
1. Open Apple **Shortcuts** → **Automation** → **+**.
2. Select **Transaction** → choose your cards → select **Run Immediately**.
3. Tap **New Blank Automation**.
4. **If logging to Flick (0 taps, auto-categorized):**
   - Add **Log Apple Pay Expense** (`Flick`).
   - Map **Amount** → `Shortcut Input (Amount)` and **Merchant** → `Shortcut Input (Merchant)`.
   - Leave **Category** blank — Flick auto-suggests it silently from your local history.
5. **If logging to CSV / Apple Numbers:**
   - Add **Format Date** (`yyyy-MM-dd HH:mm`) → **Text** (`Date,Merchant,Amount`) → **Append to File** (iCloud Drive `expenses.csv`).

### 2. Online & In-App Orders (`Banking Notification` Trigger)
1. In **Shortcuts → Automation → +**, choose **App** or your banking app's **Notification** trigger (or filter incoming SMS/mail alerts).
2. Use **Match Text** with the multi-currency patterns in [`patterns/bank-notification-regex.json`](./patterns/bank-notification-regex.json) to extract the amount and merchant.
3. Pass the matched values into **Log Apple Pay Expense** (or append to `expenses.csv`).

---

## Free Companion Tools (100% Client-Side, Zero Uploads)
- [Offline Monthly Budget Sankey Maker](https://flick-expense-tracker.com/tools/sankey-budget-maker/)
- [Budget App 10-Year Cost + 7% ETF Opportunity Calculator](https://flick-expense-tracker.com/tools/budget-app-cost-calculator/)
- [Yearly Sinking Fund & Daily Safe-to-Spend Planner](https://flick-expense-tracker.com/tools/sinking-fund-planner/)
- [Full Visual Apple Pay Guide](https://flick-expense-tracker.com/apple-pay-expense-tracker/)

## License
MIT
