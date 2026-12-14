# Credit Card Payment Categories

<ExperimentalFeatureWarning issueId="1995" />

## What it is

With this feature turned on, an on-budget account can be added as a credit card, the way nYNAB handles cards. Actual then creates a payment category for the card, named after the account, in a **Credit Card Payments** group. The payment category holds the money you need to pay the card off.

It works with envelope budgeting only. Off-budget accounts cannot be credit cards.

## Adding a card

When adding a local account, tick **Credit card** (desktop and mobile). This cannot be changed later, as in YNAB: an existing account cannot become a card, and a card cannot stop being one.

To turn an existing account into a card, add a new account with **Credit card** ticked, move the old account's transactions to it (select them all, then **Account**), and close the old account. Then clear the category of the moved starting balance: categorised as Starting Balances it would count as income on the card.

Each card has exactly one payment category, created with the card; it cannot be made by hand or linked to another card. It is named after the card's account and follows it when you rename the account; if another category in its group already has that name (two cards named alike), it gets a number, such as "Klarna (2)". While the feature is on, the payment category cannot be renamed, hidden or deleted, and the group holding it cannot be hidden or deleted; you can still move them. The one exception: the payment category is hidden exactly while its card is closed. Closing the card hides it, reopening the card shows it again.

If the Credit Card Payments group already holds a category named after the card (for example from a manual workaround), adding the card turns that category into its payment category. Deleting a card account turns its payment category back into an ordinary category.

The Credit Card Payments group is created at the top of the budget.

## Importing from nYNAB

When importing an nYNAB budget, tick **Credit card payment categories (experimental)** in the import dialog (or pass `ccPaymentCategories: true` to `importBudget` in the API). The feature is turned on for the imported budget, and every on-budget credit card or line of credit becomes a card with its payment category, keeping the budgeted amounts nYNAB had on it. Closed cards become cards too; their payment categories are hidden. Off-budget cards stay ordinary off-budget accounts. Card starting balances and non-transfer card transactions nYNAB had on Inflow: Ready to Assign (reconciliation adjustments, interest, cashback) are left uncategorised, as nYNAB's To Be Budgeted never counted them; they stay in the card's register but do not count as uncategorized transactions. Without the option the import works as before.

## How spending moves

When you categorise a card purchase, the part of it the category can cover moves into the card's payment category:

- **Funded spending:** Food has 500 and you pay 400 with the card. Food keeps 100 and the payment category gets 400.
- **Credit overspending:** Food has 300 and you pay 500 with the card. 300 moves to the payment category and Food shows -200. That 200 is new debt on the card. Unlike cash overspending, it does not reduce next month's To Budget. If you budget more into Food later in the month, the extra covers the debt and moves to the payment category.
- **Card payments:** a transfer from your checking account to the card reduces the payment category.
- **Balance transfers:** a transfer between two cards moves debt only; neither payment category changes.
- **Refunds:** a categorised refund on the card first cancels that card's unfunded debt in the category. Only the rest moves back from the payment category.
- **Income on the card** (cashback, interest, adjustments categorised to an income category) changes To Budget only. The payment category is left alone, so the card shows that amount as not set aside (negative) or holds more than the card balance (positive) until you move the money.

Each month, cash spending in a category is counted before card spending. Card transactions are then funded in date order; card transactions on the same date are funded largest first (each line of a split counts on its own); equal amounts are funded in the order they were entered (from the bottom of that day in the register upward).

## Rollover overspending

- **Off:** at the end of the month the category starts over at zero. The credit overspending stays as debt on the card, so the payment category holds less than the card balance. Only cash overspending is taken from next month's To Budget.
- **On:** the card debt carries into the same category next month as a red negative balance. Money budgeted there pays the card first, in payment-category order, and moves to the payment category. The payment category does not ask for debt a category carries, since that category pays it. Cash overspending does not carry: it is taken from next month's To Budget, as with rollover off. This also holds for a payment category that paid more than it held.

Rollover is set from a month onward, so turning it on or off recalculates that month and every later one. A category that should keep its card debt from earlier months needs rollover turned on from the first of those months.

The earlier setting "Carry uncovered card spending into next month" is removed. A budget that had it on stops carrying card debt in every category with rollover off: that debt goes back to the card and shows as not set aside in the payment category. Turn rollover on for the categories that should keep carrying it. Balances already calculated are kept until the budget is recalculated, so after upgrading use **Reset budget cache** in Settings, under Advanced settings, once on every device.

## Good to know

- Adding a card, reordering payment categories, or turning the feature on or off rebuild the budget.
- The 3, 6 and 12 month average budget actions skip payment categories.
- A card's starting balance is debt from before the budget. It is left uncategorised, so it never lowers To Budget and nothing is set aside for it. The payment category's balance shows in warning colour while it holds less than the card balance; its tooltip says how much is not set aside. Budget that amount into the payment category to pay the card; a payment beyond what the category holds is cash overspending.
- Reconciling a card creates its balance adjustment uncategorised and marked like a starting balance: it changes the card balance only and does not count as an uncategorized transaction. A rule that categorises, splits or transfers it takes precedence.
- Turning the feature off turns payment categories back into ordinary categories, and all numbers return to Actual's normal behaviour, except that a card's starting balance stays uncategorised: it still lowers neither To Budget nor any category.
- Undo history and changes synced from older app versions can still rename or hide a payment category; renaming the card account restores its name, and a hidden payment category keeps **Show** in its menu. **Show** on the payment category of a closed card is undone until the card is reopened.
- With the feature off, a payment category can be deleted. Turning the feature back on does not recreate it; replace the card account as described above.
