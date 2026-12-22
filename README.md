SMART EXPENSE TRACKER

Video Demo: (https://youtu.be/6qCE9uEunb0)

Description:

Smart Expense Tracker is a command-line personal finance application built in Python as my final project for Harvard University's CS50's Introduction to Programming with Python (CS50P). It helps users log daily expenses by category, view formatted spending summaries in the terminal, and export clean PDF expense reports.

Key Features

• Expense Logging: Records item names, categories (Food, Travel, Bills, Other), amounts, and automatic timestamps (YYYY-MM-DD) into a persistent expenses.csv file.
• Input Validation: Ensures expense amounts are valid positive numbers and prevents empty item or category entries.
• Terminal Summary View: Reads recorded transactions and displays them in a structured ASCII grid table alongside the calculated total expenditure using tabulate.
• PDF Report Generation: Exports a styled, tabular PDF summary (report.pdf) with formatted headers and total calculation using fpdf2.

Technologies & Libraries Used

• Language: Python 3
• Standard Libraries: csv, datetime, pathlib
• Third-Party Libraries:
	• tabulate — For rendering grid-formatted tables in the terminal
	• fpdf2 — For generating structured PDF expense reports
• Testing: pytest

Project Structure

• project.py — Main CLI application containing main(), add_expense(), get_summary(), and export_pdf().
• test_project.py — Unit tests verifying expense logging, summary calculation, PDF generation, and error handling.
• requirements.txt — Lists required third-party dependencies (tabulate, fpdf2).

How to Run Locally

1. Clone the repository:bash
git clone https://github.com
cd your-repo-name
Use code with caution.
2. Install the required dependencies:bash
pip install -r requirements.txt
Use code with caution.
3. Run the application:bash
python project.py
Use code with caution.
4. Run the test suite:bash
pytest test_project.py
Use code with caution.
