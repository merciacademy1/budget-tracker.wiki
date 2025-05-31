Ultimate Annual Budget Tracker Usage Instructions

This guide provides step-by-step instructions for using the Ultimate Annual Budget Tracker application, a desktop tool for managing personal or business finances. These instructions assume you have installed the executable file (budget_tracker.exe) on your system. The application helps you track transactions, set budgets, monitor savings goals, and generate financial reports.



Getting Started

After installing and launching budget_tracker.exe, the application will initialize a SQLite database (budget_tracker.db) in the same directory as the executable. On first launch, you may be prompted to select a user profile. Follow these steps to begin:





Select a User Profile (if prompted):





Choose a profile (Personal, Student, Solo Entrepreneur, Family, or Small Business) to load default budget categories tailored to your needs.



Optionally load sample data to explore the application’s functionality.



Customize Settings:





Select a currency (e.g., USD, EUR) from the dropdown at the top.



Enable/disable Dark Mode using the checkbox for better visibility.



Usage Instructions

Selecting a User Profile





Go to File > Change User Profile in the menu bar.



Select a profile from the dialog (e.g., Personal, Student).



Confirm whether to reset budget categories to the defaults for the selected profile.



Optionally load sample transactions for the profile (this will clear existing transactions).



The application will update budget categories and refresh the interface.

Managing Transactions





Navigate to the Transactions tab.



Add a Transaction:





Enter the Date (use the calendar picker or type YYYY-MM-DD).



Provide a Description (e.g., "Grocery Shopping").



Set the Amount (positive number; use the spin box).



Choose a Category from the dropdown (e.g., Food, Housing).



Select Type (Income or Expense).



Add optional Notes for details.



Click Add Transaction to save.



Edit a Transaction:





Select a transaction in the table (click the row or use arrow keys).



Click Edit Transaction or double-click the row.



Modify the details in the form.



Click Update Transaction to save changes or Cancel Edit to discard.



Delete a Transaction:





Select a transaction in the table.



Click Delete Transaction.



Confirm deletion in the dialog.



Filter Transactions:





Use the Filter dropdowns to select a category, type (Income/Expense), or month.



Click Apply Filter to update the table.



Click Reset Filter to show all transactions.

Setting Budgets





Go to the Budget tab.



In the table, edit Monthly Budget and Annual Budget amounts for each category.





Click a cell to edit and enter a number (e.g., 500.00 for $500).



Click Save Budget to store changes.



Click Reset to Default to revert to the default budget template for your user profile (confirm to proceed).

Generating Reports





Navigate to the Reports tab.



Select a report type from the dropdown:





Monthly Expenses: Expenses by category for the current month.



Annual Trends: Income and expense trends by month for the year.



Category Breakdown: Income and expenses by category for the year.



Income vs. Expenses: Total income, expenses, net balance, and savings rate.



Click Generate Report to display the report text and chart.



Click Export Report to save:





Choose PDF (includes text and chart), TXT (text only), or CSV (tabular data).



Select a file name and location.



Note: PDF export requires the reportlab library; if unavailable, the application may default to TXT.

Managing Financial Goals





Go to the Goals tab.



Set a Savings Goal:





Enter a target amount in the Savings Goal field (e.g., 10000.00 for $10,000).



Click Set Goal to save.



Progress is updated automatically based on transactions in the "Savings" category.



Add a New Goal:





Click Add Goal to open a dialog.



Enter:





Goal Name (e.g., "Vacation Fund").



Target Amount (e.g., 5000.00).



Current Amount (e.g., 1000.00 for current savings).



Target Date (use the calendar picker).



Click OK to save.



Remove a Goal:





Select a goal in the table.



Click Remove Goal.



Confirm deletion in the dialog.

Importing and Exporting Data





Import Data:





Go to File > Import Data.



Select a file (CSV, Excel, or JSON) with columns: date (YYYY-MM-DD), description, amount, category, type (Income/Expense), and optional notes.



The application validates and imports valid transactions.



A message confirms success or displays errors.



Export Data:





Go to File > Export Data.



Choose CSV, Excel, or JSON format.



Specify a file name and location.



All transactions are exported with columns: date, description, amount, category, type, notes.

Customizing Settings





Currency:





Select a currency from the dropdown (e.g., USD, EUR, JPY) at the top.



The interface updates to reflect the chosen currency.



Dark Mode:





Check/uncheck the Dark Mode box to toggle between light and dark themes.



Changes are saved automatically and applied instantly.

Additional Features





Launch Calculator:





Go to Tools > Calculator to open your system’s calculator (e.g., calc.exe on Windows).



View Documentation:





Go to Help > Documentation to open the online wiki (requires internet).



About:





Go to Help > About to view application details and version information.



Notes





The application saves data in budget_tracker.db in the same directory as the executable.



Ensure the executable has write permissions in its directory to create/update the database.


Status messages (e.g., "Transaction added successfully") appear in the status bar at the bottom for 5 seconds.