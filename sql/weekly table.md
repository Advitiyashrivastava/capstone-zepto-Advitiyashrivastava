import sqlite3  
import pandas as pd  
import os

\# Ensure the necessary tables are loaded  
if not os.path.exists('data/clean\_daily\_sales.csv'):  
    print("Error: data/clean\_daily\_sales.csv does not exist. Please run the generation and cleaning cells first.")  
else:  
    clean\_daily\_sales \= pd.read\_csv("data/clean\_daily\_sales.csv")  
    calendar \= pd.read\_csv("data/calendar.csv")

    \# Connect to in-memory database  
    conn \= sqlite3.connect(":memory:")  
    clean\_daily\_sales.to\_sql("clean\_daily\_sales", conn, index=False, if\_exists="replace")  
    calendar.to\_sql("calendar", conn, index=False, if\_exists="replace")

    \# Prepare and execute your SQL query  
    query \= """  
    SELECT  
        d.sku\_id,  
        c.week\_no,  
        c.week\_start,  
        c.is\_festive\_week,  
        c.festival\_label,  
        7.0 \* AVG(d.units\_sold) AS weekly\_units,  
        MAX(d.price\_inr) AS price\_inr  
    FROM clean\_daily\_sales AS d  
    INNER JOIN calendar AS c  
        ON d.sale\_date \= c.date  
    GROUP BY  
        d.sku\_id,  
        c.week\_no,  
        c.week\_start,  
        c.is\_festive\_week,  
        c.festival\_label  
    ORDER BY  
        d.sku\_id,  
        c.week\_no;  
    """

    weekly\_demand \= pd.read\_sql\_query(query, conn)

    \# Save and display result  
    weekly\_demand.to\_csv("data/weekly\_demand.csv", index=False)  
    print("Query executed successfully\! Saved results to data/weekly\_demand.csv")  
    display(weekly\_demand.head())

    conn.close()  
