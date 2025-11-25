 Build My Renovation Tracker Desktop App using TAURI and SQLite as the database

You are an expert full-stack developer.
I want you to design and develop a local desktop application (in Python + SQLite or Java + embedded DB) for managing my home renovation project expenses.
This is not a standard accounting app — it must handle advances, daily expenses, machine rentals, and material purchases, all linked hierarchically.

🏠 Project Background

This is a house renovation, not new construction.

Prem is the contractor (supervisor). He doesn’t handle payments but gets an advance and profit later.

I pay all workers and purchase materials directly.

I provide advances:

₹25,000 to Prem for small materials (sand, gravel, etc.).

₹25,000 to Mistri (mason) weekly, which he distributes among helpers.

Daily, I record:

How many mistris, helpers, plumbers, electricians, etc.

Machine rentals (e.g., jackhammer, grinder) and whose budget they belong to.

Materials purchased, with quantity, rate, total, and who paid (advance or direct).

Total budget: ₹18,00,000 (extendable to ₹20,00,000).

⚙ Functional Requirements
1. Dashboard

Displays:

Total spent so far.

Remaining budget.

Category-wise expense summary (Labour, Material, Machine, Others).

Advance balances for Prem, Mistri, and others.

% of budget used (with progress bar or pie chart).

2. Advance Register

Fields:

AdvanceID (PK)

Date

Person (Prem, Mistri, etc.)

Amount

Purpose

Balance (auto-updated)

Each advance will have linked expenses deducted automatically.

3. Expense Register

Fields:

ExpenseID (PK)

Date

Category (Labour, Material, Machine, Plumbing, Electrical, Misc)

Description (e.g., “Helper 1 – 1200”, “Cement 15 bags @ 325”)

Qty (optional)

Rate (optional)

Amount

PaidFrom (Prem Advance / Mistri Advance / Direct Payment)

AdvanceID (FK → Advance Register)

Vendor / Supplier (optional)

Remarks

4. Machine Rentals

Sub-table under expenses (or same table with Category = Machine)

Fields:

MachineType (Jack Hammer, Grinder, etc.)

DaysUsed

RatePerDay

TotalAmount

AssignedTo (Prem / Mistri / Direct)

Linked to the main ExpenseID.

5. Reports

Daily Summary – Total spent, number of labours, materials, and machine costs.

Category Summary – Cumulative totals for each category.

Advance Summary – Remaining balances per person.

Budget Tracker – Graphs for budget vs actual.

🧩 Database Schema (SQLite recommended)
TABLE Advances (
  AdvanceID INTEGER PRIMARY KEY AUTOINCREMENT,
  Date TEXT,
  Person TEXT,
  Amount REAL,
  Purpose TEXT,
  Balance REAL
);

TABLE Expenses (
  ExpenseID INTEGER PRIMARY KEY AUTOINCREMENT,
  Date TEXT,
  Category TEXT,
  Description TEXT,
  Qty REAL,
  Rate REAL,
  Amount REAL,
  PaidFrom TEXT,
  AdvanceID INTEGER,
  Vendor TEXT,
  Remarks TEXT,
  FOREIGN KEY (AdvanceID) REFERENCES Advances(AdvanceID)
);

TABLE Machines (
  MachineID INTEGER PRIMARY KEY AUTOINCREMENT,
  ExpenseID INTEGER,
  MachineType TEXT,
  DaysUsed INTEGER,
  RatePerDay REAL,
  TotalAmount REAL,
  AssignedTo TEXT,
  FOREIGN KEY (ExpenseID) REFERENCES Expenses(ExpenseID)
);

🧱 UI Layout (Desktop App)

Use Tkinter (Python) or JavaFX (Java) with tabbed interface:

Dashboard Tab

Budget summary and pie chart.

List of top 5 recent expenses.

Advance balances.

Advance Register Tab

Table view (list of advances).

Add/Edit/Delete advance entries.

Auto-calculated balance after deductions.

Expense Entry Tab

Form to add daily expenses.

Dropdown for Category, PaidFrom, and linked advance.

Auto-calculates total from Qty × Rate if entered.

Reports Tab

Filters by date range, category, or advance person.

Export to Excel/PDF.

🧰 Additional Features

Local database file (renovation.db) stored in app folder.

Backup and restore option (simple export/import of DB).

Export reports to Excel.

Validation for numeric fields.

Optional dark/light theme toggle.

🧾 Example Entries

Advances Table

Date	Person	Amount	Purpose	Balance
05-11-2025	Prem	25000	Sand/Gravel & Misc	0
05-11-2025	Mistri	25000	Labour payments	5000

Expenses Table

Date	Category	Description	Amount	PaidFrom	AdvanceID
06-11-2025	Labour	Mistri (1) + 3 Helpers	4900	Mistri Advance	2
06-11-2025	Machine	Jack Hammer rent	750	Prem Advance	1
07-11-2025	Material	Cement 15 bags @325	4875	Direct	NULL
🎯 Goal

To have a simple, professional renovation tracker where:

I can see who spent what, when, and from which advance.

The app automatically updates the advance balances and budget used.

I can export the data anytime to Excel for record-keeping