# Chinook SQL Data Analysis Project

## Project Overview

This project explores the Chinook sample database, which represents a digital music store.

The objective is to use SQL and Python to analyze sales data, answer business questions, and visualize the results.

## Business Questions

This project answers three main questions:

1. What are the 10 best-selling tracks?
2. Which country generates the most revenue?
3. Who is the top-performing sales employee?

## Technologies Used

- Python
- SQLite
- SQL
- Pandas
- Matplotlib
- Jupyter Notebook

## Project Structure

```text
chinook-sql-project/
│
├── Chinook_SQL_Project.ipynb
├── Chinook_Sqlite.sqlite
├── requirements.txt
├── README.md
└── .gitignore
```

## Analysis Process

- Downloaded and connected to the Chinook SQLite database.
- Explored database tables, columns, and relationships.
- Used SQL JOIN, GROUP BY, ORDER BY, and aggregate functions.
- Loaded SQL query results into Pandas DataFrames.
- Created visualizations using Matplotlib.

## Key Findings

Results from running the notebook's SQL queries against `Chinook_Sqlite.sqlite`:

- **Best-selling tracks:** The top 10 tracks are tied at 2 units sold each (based on `SUM(InvoiceLine.Quantity)`): "A Cor Do Sol" (Track 298), "A Melhor Forma" (2792), "A Novidade (Live)" (1099), "Abraham, Martin And John" (1785), "Aces High" (1344), "All Along The Watchtower" (2991), "Amor De Muito" (264), "Ando Meio Desligado" (530), "As Rosas Não Falam (Beth Carvalho)" (671), and "Azul" (871).
- **Highest-revenue country:** USA — $523.06 total revenue (91 invoices).
- **Top-performing employee:** Jane Peacock (Sales Support Agent) — $833.04 total revenue (146 invoices, 21 customers).

## Installation and Usage

Clone the repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd chinook-sql-project
```

Create a virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate
```

Install dependencies:

```bash
python -m pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
python -m notebook
```

Open `Chinook_SQL_Project.ipynb` to explore the analysis.

## Project URL

This project is part of the [Querying SQL with Python](https://roadmap.sh/projects/querying-sql-python) challenge from roadmap.sh.

## Author

Mounir Ghafir
