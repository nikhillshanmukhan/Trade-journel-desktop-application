# Trading Journal — Desktop Application

A lightweight Python desktop application for recording trade details in a structured journal and exporting entries to an Excel workbook.

## Features
- Enter trade date, instrument, direction, entry and exit prices.
- Record position size, stop loss and take profit.
- Capture trade rationale, market conditions and emotional state.
- Record trade outcome and lessons learned.
- Export the current journal entries to `trading_journal.xlsx`.
- Clear the form to prepare another entry.

## Technology
- Python 3
- Tkinter and ttk for the desktop interface
- pandas for tabular data handling
- An Excel writer engine supported by pandas (such as openpyxl)

## Setup
1. Install Python 3.
2. Install dependencies:

   ```bash
   python -m pip install pandas openpyxl
   ```

3. Run the application:

   ```bash
   python Tradingjournal.py
   ```

Tkinter must be available in your Python installation.

## Data persistence note
The current script keeps entries in an in-memory list during the running session and writes that list to Excel when Save Trade is used. It does not load existing workbook entries at startup. Restarting the application therefore starts a new in-memory session; back up any workbook you want to retain.

## Potential improvements
- Validate numeric fields and trade dates.
- Load existing journal data when the application starts.
- Add filters, performance summaries and risk/reward calculations.
- Store records in SQLite for more reliable persistence.

## License
No license is currently specified.
