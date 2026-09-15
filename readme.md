Expense Tracker 

This is a simple browser-based expense tracker. With this, you can add income or expenses and see your balance live without using real money. Everything is saved locally on your browser.

Files:

index.html - page structure
style.css - styling
script.js - app logic (function to add/remove  transactions and calculate totals)

How to run this program:

- Open a new terminal and put:

python3 -m http.server 8000

- Then visit: 
http://localhost:8000 (Paste this to your local browser)

How it works:

- Enter a description and amount, then click "Add transaction".

- Use a positive number to indicate income, and a negative number to indicate expenses.

- Balances, total income, and total expenses are all calculated automatically.

- Transactions are stored in your browser's localStorage, so that they survive page reloads – although they are stored per origin, so file:// and localhost:8000 will be treated as different origins.

- Click the "x" next to a transaction to delete it.