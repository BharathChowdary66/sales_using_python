# sales_using_python
I created a small SQLite database using Python and inserted multiple product sales records into a table.
Then, I executed SQL queries directly from Python to get useful insights like:

Total quantity sold per product

Total revenue generated per product

Finally, I visualized the results using bar charts inside Python.

🛠 Tools Used

Python

SQLite (via sqlite3 module)

Pandas

Matplotlib

🧾 Key Functions Used

sqlite3.connect() → connect to database

cursor.execute() → run SQL queries

pandas.read_sql_query() → load SQL results into DataFrame

matplotlib.pyplot.bar() → create charts
