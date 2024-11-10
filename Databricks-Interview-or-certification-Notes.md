Welcome to the DataBricks. 
Below is the important list or topic which help to to pass interview or certificates.

1. There are two type of Databricks resource deployment.
   * **Control Plane:** Control plan reside into your databricks. Whenever we create databricks workspace it is deployed in control plan with services like Notebook, UI, cluster manager
   * **Data Plane:** Storage plan are deployed in your own subscription. it is used DBFS also if you create cluster this also deployed into data plane 

2. Databricks support Spark, Python, SQL, R and Java

3. Pricing tier: Standard, Premium and Free trial 14 Days

4. Magic command: This command provide flexibility to run command on notebook other then set Notebook language. You can use % then language name like %sql, %python or %fs

5. **Markdown** magic command: This command use to display comments or remark on Notebook execution time. This show simple text not execute any task. You can use # or ## to format text, * or | also u can use few HTML command

6. **%run:** Its allow to run notebook from other notebook
   example %run ./other_ntebook_name

7. **dbutils:** command are provided utility command and environment related command

8. Difference between **dbutils** and **fs** command?
   dbutils can use in your python code and also store output into variable and use into your code but fs is not having same facility.
   example var = dbutil.fs.ls('/databrciks-datasets')

9. ###  Delta lake is open source technology. its enabled the building Lakehouse. Delta lake is not a Data warehouse.
   Delta Lake is component which deployed on the cluster as part of the databricks runtime. If you create table it store data as datafile into storage along **with transaction.log**  
   * Transaction log know as Delta log also
   * It is single truth for data-bricks
   * Each committed transaction recorded into JSON file. it store each operation search,alter,update condition filter and 2nd affected data files.
   * JSON log file store into the Delta log directory. Log file store in folder ### _delta_log under table location.
   ### * Under line delta file format is Parquet and JSON
   ### * Advantage:
         * Bring ACID transaction to object level
         * Handle scalable meta data
         * Full audit trail changes

10. How to describe table meta data?
    ### DESCRIBE DETAIL TABLE_NAME - It shows important information about table like location, partition, created, number of files(numFiles) ect.

11. Default **location **of the table is 'dbfs:/user/hive/warehouse/table_name'

12. DESCRIBE HISTORY table_name - It shows all history command which executed on  tables

13. How many file type available in _delta_log folder? <BR>
    There are two file type .JSON and .crc check sum file

14. Time Travel: Delta record the every operation as versioned which provide full Audit trail data
    * Query of older version of table in two different way
      #### Using TIMESTAMP
            SELECT * FROM table_name TIMESTAMP AS OF "2024-11-10"
      #### Using version number
            SELECT * FROM table_name VERSION AS OF 20
            SELECT * FROM table_name@V20

15. What is Compacting in Databricks?<BR>
    Databricks compacting the file small file into larger file to improve performance. we can use PTIMIZE command:
    #### OPTIMIZE command
    * OPTIMIZE table_name

16. ZOrder indexing: Co-locating and reordering column information in the same set of file
    #### OPTIMIZE command
    * OPTIMIZE table_name **ZORDER BY** column_name

17 VACUUM a Delta table <BR>
   Vacuum command is use for remove uncommitted files. Default retention period is 7. Its mean vacuum will not allow to delete the file before 7 days. 
   #### Vacuum Command
        * VACUUM table_name [retention period]
   **Note** `if you run vacuum command then you lost operation history data also` so no time travel

 
 
 
