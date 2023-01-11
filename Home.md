# Welcome to the project blog

## 2023-01-11 New Year, New Code
Today I removed the old repository and started over.

Why? Because I erred in assumung that arrays of LOBs over 32KB were not supported by the Db2 JDBC dirver. It turned out that this limitation applies only when using a byte array to manipulate the LOB in an array row. Using a java.sql.Blob instead, all is well.

I have reverted the design back its original form, before I complicated it to cater for this non-issue. The new code has been successfully tested, saving and retrieving arrays of session attributes with mixed sizes up to the 2MB limit imposed by the schema definition. Save and retrieve operations are both now done by a single call to the database, instead of multiple calls.
