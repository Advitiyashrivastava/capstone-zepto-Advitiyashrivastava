\# Connect to an in-memory SQLite database  
conn \= sqlite3.connect(":memory:")

\# Register DataFrames as SQL tables  
forecast\_df.to\_sql("forecast\_next4w", conn, index=False, if\_exists="replace")  
sku\_master\_df.to\_sql("sku\_master", conn, index=False, if\_exists="replace")

\# Your SQL query wrapped in a Python string  
query \= """  
WITH sku\_value AS (  
    SELECT  
        sku\_id,  
        SUM(value\_inr) AS total\_4week\_value  
    FROM forecast\_next4w  
    GROUP BY sku\_id  
),

category\_sku AS (  
    SELECT  
        s.category,  
        f.sku\_id,  
        v.total\_4week\_value  
    FROM sku\_value v  
    JOIN sku\_master s  
        ON v.sku\_id \= s.sku\_id  
    JOIN forecast\_next4w f  
        ON v.sku\_id \= f.sku\_id  
    GROUP BY  
        s.category,  
        f.sku\_id,  
        v.total\_4week\_value  
),

ranked AS (  
    SELECT  
        category,  
        sku\_id,  
        total\_4week\_value,  
        RANK() OVER (  
            PARTITION BY category  
            ORDER BY total\_4week\_value DESC  
        ) AS sku\_rank,  
        SUM(total\_4week\_value) OVER (  
            PARTITION BY category  
        ) AS category\_total\_value  
    FROM category\_sku  
)

SELECT  
    category,  
    sku\_id,  
    ROUND(total\_4week\_value, 2\) AS total\_4week\_value,  
    sku\_rank,  
    ROUND(  
        total\_4week\_value \* 100.0 / category\_total\_value,  
        2  
    ) AS category\_value\_share\_pct  
FROM ranked  
WHERE sku\_rank \<= 3  
ORDER BY category, sku\_rank;  
"""

\# Execute the query and print output  
result \= pd.read\_sql\_query(query, conn)  
conn.close()

result  
