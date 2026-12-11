# Pocket Ledger

A simple money tracker for your checking account. See your balance today, what's coming up, and where it's heading in the weeks ahead. Track bills, paydays, savings and credit card payoff.

**Open the app:** https://junkin25.github.io/pocket-ledger/

**Easy-to-read help page:** https://junkin25.github.io/pocket-ledger/help.html

- Free, with no account or sign-up.
- Your data is saved **on your own device**, and optionally in **your own Google Drive** so your phone and computer stay in sync. Nobody else can see it, including the person who shared this link.
- Works offline once installed.

---

## 1. Install the app

### Android (Chrome)
1. Open the link above in **Chrome**.
2. Tap **⋮** (top right), then **Install app**. On some phones it's **Add to Home screen**, then **Install**.
3. Open Pocket Ledger from your home screen.

### iPhone or iPad (Safari)
1. Open the link in **Safari**. Other browsers on iPhone can't install apps.
2. Tap the **Share** button (the square with an arrow).
3. Scroll down, tap **Add to Home Screen**, then **Add**.

### Windows or Mac: Google Chrome
1. Open the link in Chrome.
2. Click the **install icon** at the right end of the address bar, or go to **⋮ → Cast, save and share → Install page as app**.
3. It opens in its own window and appears in your Start menu or Applications.

### Windows or Mac: Microsoft Edge
1. Open the link in Edge.
2. Click **⋯ → Apps → Install this site as an app**.

### Firefox or any other browser
Just bookmark the link. Everything works, but it opens as a normal web page instead of an installed app.

> **Each device keeps its own data** unless you connect Google Drive (see "Sync with Google Drive" below). Without Drive, pick one main device to log on, or move data between devices with Back up and Restore.

---

## 2. Set up your finances (about 15 minutes, once)

Have your banking app open. Do these in order.

### Step 1: Starting balance
1. Tap **Set starting balance**.
2. Enter what your bank shows **right now**, and today's date.

Everything is tracked from this point forward. Don't try to enter past months.

### Step 2: Paydays
1. Tap **Manage bills & paydays**.
2. Set **Type** to **Income (money in)**.
3. Enter the name (for example "Paycheck"), your **take-home amount** (after taxes, not gross), and how often it comes: **Weekly** on a weekday, or **Monthly** on a date.
4. Tick **Deposited automatically** so it adds itself on payday, then tap **Add**.

Add any other regular income the same way.

### Step 3: Bills
In the same panel, with **Type** set to **Bill (money out)**, add every recurring bill: rent or mortgage, utilities, phone, internet, insurance, car payment, subscriptions, credit card payments.

- **Autopay on:** your bank pays it automatically, and it's marked paid on its due date.
- **Autopay off:** you pay it yourself. You'll get a reminder, then tap **Mark paid**. If a manual bill is due on a weekend, the reminder comes the Friday before.
- **Note:** optional, for things like an account nickname or an interest rate. Never enter card or account numbers.
- **Rounding:** if your bank rounds purchases and bills up to the next dollar (a "round-up" savings feature), turn on rounding in **Settings** so the app matches your bank. It's off for new users.
- **$0 bills:** use $0 for a card with no balance. It shows as "Nothing due."
- **Bills that don't come every month:** under **Repeats**, choose **Every 3 months**, **Every 6 months** or **Yearly**, then the day and the **month** it's next due (for Yearly, the month it's due). For example, car insurance every 6 months on the 12th, next due in March, appears in March and September.

### Shortcut: import Steps 2–4 from a spreadsheet
Instead of typing each item, you can fill in a spreadsheet and import it all at once.

1. Get the template: tap **Manage bills & paydays → Get the template**, or download [bills-template.csv](https://junkin25.github.io/pocket-ledger/bills-template.csv).
2. Open it in Excel or Google Sheets. Replace the example rows with your own, one bill, payday or savings transfer per row:

| Column | What to enter |
|---|---|
| Name | e.g. Rent |
| Type | **Bill**, **Income** or **Savings** |
| Amount | e.g. 1200.00 (take-home amount for paychecks) |
| Category | One of your categories, such as Housing or Utilities (blank for Income and Savings). Add any new ones in the app first; unknown names go to Other. |
| Repeats | **Monthly**, **Weekly**, **Every 3 months**, **Every 6 months** or **Yearly** |
| Day | 1–31, or a weekday like **Friday** for weekly |
| Month | Only for Every 3 months, Every 6 months and Yearly: the month it's next due, like **Mar** (leave blank otherwise) |
| Autopay | **Yes** if it happens automatically, **No** for a reminder |
| Note | Optional |

3. Save it as **CSV**. In Excel: **File → Save As → CSV**. In Google Sheets: **File → Download → Comma-separated values (.csv)**.
4. In the app, tap **Manage bills & paydays → Import from spreadsheet** and pick the file.
5. Check the preview. Rows with a problem are listed with what to fix, and bills you already have are skipped. Tap **Add** to finish.

Importing only adds items. It never removes or replaces anything.

### Step 4: Savings (optional)
1. Add your regular savings transfer with **Type** set to **Savings transfer**.
2. Leave automatic **off** to get a reminder each time, with **Mark done** and **Skip** buttons. Turn it on if your bank moves the money for you.

### Step 5: Credit cards (optional)
1. In **Credit cards**, tap **Add card**.
2. Enter the balance and interest rate (APR) from your latest statement, and choose the bill that pays it.

Each card then shows its payoff date and the interest left to pay.

**Paying extra:** add a bill named something like "Extra card payment." Extra payments go to the highest-rate card first. When a card is paid off, its payment rolls over to the next card.

**Buying on a card:** once you've added a card, the **Add an expense** form shows a **Paid with** menu. Choose the card instead of **Checking account**, and the purchase:
- counts in your spending and categories like any other expense
- is added to that card's balance (and its payoff date), instead of coming out of your checking balance
- is tagged with the card's name in your expense list

To change how something was paid, tap **Edit** on the expense and change **Paid with**. Rounding up never applies to card purchases.

**Making an extra payment to a card:** tap **Pay** on the card (or pick the **Card payments** category in **Add an expense**). A **Pays off** menu appears instead of **Paid with**. Choose the card, enter the amount, and the payment:
- comes out of your checking balance on its date
- lowers that card's balance right away (or on its date, if you date it ahead), and moves its payoff date up
- shows on the card as a payment, and in your expense list tagged **Pays off** and the card's name

Leave **Pays off** on **(none)** for a card payment you don't want taken off a card's balance. To fix a payment, tap **Edit** on the expense and change **Pays off**. Deleting it puts the card balance and checking back. Use this for payments you make yourself; your regular card bill already lowers the card it's linked to.

### Step 6 (optional): Make the categories yours
Under **Add an expense**, tap **Edit categories** to:
- **Add** a category (for example Pets or Kids), with its own color.
- **Rename** one. Past entries and bills move to the new name.
- **Change a color** by tapping its color square.
- **Delete** one you don't use. Anything filed under it moves to Other.

### Step 7: Check it
- The balance at the top should match your bank.
- Switch the chart to **Next 3 mo** to see your forecast. The low point warns you before money gets tight.
- Tap **Settings** (under your balance) to choose your alert level and how far ahead to look (the default is below $500 within 7 days), and to turn rounding up on or off.

---

## 3. Everyday use (about a minute a day)

| When this happens | Do this |
|---|---|
| You buy something | Type the amount, pick a category, press **Enter**. Use **Yesterday** if you forgot. |
| You pay a manual bill | Tap **Mark paid** (change the amount if it was different). |
| A paycheck arrives early | Tap **Got it early** under Deposits. |
| You move money to savings | Tap **Mark done**, or **Skip** for that week. |
| You order something that charges later | Add it, tap **Edit**, tick **Pending, not billed yet**. When it's charged, tap **Pending** next to your balance to see every pending order (from any month) and tap **Paid**. If you set your starting balance while an order was still waiting to be charged, take it out of the starting balance and mark the order pending. |
| You buy something on a credit card | Add it as usual, and choose the card under **Paid with**. |
| You make an extra card payment | Tap **Pay** on the card, enter the amount, press **Enter**. |
| Your card statement arrives | Tap **Update balance** on that card. |
| A bill's amount or date changes | **Manage bills & paydays**, then **Edit** that bill. |
| You made a mistake | Tap **Edit** or **Delete** on the entry. |
| You want to see what's coming | Tap **Look ahead** under your balance for a day-by-day list of the next 1, 2 or 4 weeks: every bill, payday and savings transfer, the balance after each day, and the lowest point. **Copy as text** lets you paste it into a message. |
| Once a week | Compare with your bank, and tap **Update balance** if it's off. |

---

## 4. Sync with Google Drive (optional)

Connect Google Drive to use the same data on your phone, computer and tablet, and to keep a copy safe if you lose a device. Your data goes to **your own** Google Drive; nobody else can see it.

### Connect
1. Tap **Connect Google Drive** at the top and choose your Google account.
2. Allow access. The app can only see and change the files **it creates**, not anything else in your Drive.
3. The status next to it changes to **Drive · synced** with the time. In your Drive you'll find a **Pocket Ledger** folder with `pocket-ledger-data.json`.
4. On each other device, open the app and tap **Connect Google Drive** with the same account. Your data appears.

Changes save to Drive a few seconds after you make them, and each time you open the app it picks up changes from your other devices. If you edit on two devices before they sync, the changes are combined, not overwritten. The app still works offline and syncs when you're back online.

If the status says **sign in again to sync** (Google sign-ins last about an hour), tap **Sign in to sync**. Nothing is lost while it waits.

### Sync password (recommended)
Without one, the file in your Drive is plain text: anyone who can open your Google Drive could read it. To encrypt it:
1. Tap **Settings** (under your balance), then **Set a sync password**.
2. Your other devices will show **Enter sync password**. Type it once on each.

If you forget the sync password, the Drive copy can't be opened, but each device keeps its own copy. You can change it or turn it off in **Settings**. Turning on **2-Step Verification** for your Google account is also a good idea.

To stop syncing a device, tap **Disconnect**. Your data stays on the device and in Drive.

---

## 5. Backups (important)

Without Google Drive, your data lives only in this app on this device. If you clear your browser data, reset or lose the device, it's gone unless you have a backup. With Drive, a backup file still protects you from mistakes, like deleting the wrong entries, which sync to every device.

### Make a backup (weekly)
Tap **Back up** at the top. You'll be asked to choose a **password** for the backup (recommended). The file is then encrypted, so anyone who gets hold of it sees only scrambled text. **If you forget the password, the backup can't be opened by anyone, including you**, so store it in a password manager or somewhere safe. You can also choose **Save without a password**.

Then:
- **Phone:** your share menu opens. Pick **Drive**, **Dropbox**, **OneDrive**, email, or any storage app you use, and save the file there.
- **Computer:** the file saves to your **Downloads** folder. Drag it into your cloud storage folder.

The backup is a file named like `pocket-ledger-backup-2026-12-02.txt`.

The app reminds you if you haven't backed up in 7 days (30 days if you're synced with Google Drive).

### Restore a backup, or move to a new device
1. Install the app on the new device.
2. Get the backup file onto it.
3. Tap **Restore**, pick the file, and enter its password if it has one. On a phone, the file picker lets you open it straight from Drive or Dropbox: tap **☰** in the picker and choose the app.

Restore **replaces** everything on that device with the backup.

**Never share your backup file.** It contains all your financial entries.

---

## 6. Troubleshooting

| Problem | Fix |
|---|---|
| No "Install app" option | Use Chrome or Edge (Safari on iPhone), and make sure the address starts with `https://`. |
| My entries disappeared | Browser data was cleared. Tap **Restore** with your latest backup. |
| Phone and computer show different numbers | Connect Google Drive on both, or tap **Sync now** on each. Without Drive they don't sync. |
| "Sign in to sync" or "Enter sync password" | Tap the button next to the status and sign in, or type your sync password. |
| Balance doesn't match the bank | Check for pending purchases, then tap **Update balance** with your bank's current balance. |
| An autopay bill shows on the wrong day | Edit the bill's day under **Manage bills & paydays**. |

---

*Your data is stored in your browser on your device and, if you connect it, in your own Google Drive. This site never receives or saves it. See the [privacy policy](https://junkin25.github.io/pocket-ledger/privacy.html).*
