Welcome to the DataBricks. 
Below is the important list or topic which help to to pass interview or certificates.

1. There are two type of Databricks resource deployment.
   * **Control Plane:** Control plan reside into your databricks subscription. Whenever we create databricks workspace it is deployed in control plan with services like Notebook, UI, cluster manager. It is in **Databricks subscription.**
   * **Data Plane:** Storage plan are deployed in your own subscription. it is used DBFS also if you create cluster this also deployed into data plane. 
**Customer Subscription**

1.1. Which resource created while create Databricks
     1. Workspace
     2. storage
     3. Network security group
     4. Virtual net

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
     * Under line delta file format is Parquet and JSON
   ### * Advantage:
         * Bring ACID transaction to object level
         * Handle scalable meta data
         * Full audit trail changes

10. How to describe table meta data?
    * **DESCRIBE DETAIL TABLE_NAME** - It shows important information about table like location, partition, created, number of files(numFiles) ect.

11. Default **location **of the table is **`dbfs:/user/hive/warehouse/db_name`**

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

17. VACUUM a Delta table
   Vacuum command is use for remove uncommitted files. Default retention period is 7. Its mean vacuum will not allow to delete the file before 7 days. 
     #### Vacuum Command
       * VACUUM table_name [retention period]
   **Note** `if you run vacuum command then you lost operation history data also` so no time travel

18. What is meaning of output -1 while delete the record from delta table
    `Its shows all data has been removed `

19. Restore deleted data
      > RESTORE TABLE table_name TO VERSION OF 20

20. What happened while execute vacuum with retention period 0
    * VACUUM table_name RETAIN 0 HOURS -  it will not delete the file as default retention period is 7
    * So just change period `SET spark.databricks.delta.retentionDurationCheck.enabled = false;` Then you can run 0 retention period command

21. Database: Databases is Databricks is Schema in Hive metastore. You can use any command to create database. **By default there is default database**
      ### Command    
          CREATE DATABASE db_name
          CREATE SCHEMA db_name
      
      * When we create database/schema in databricks folder is create default storage with name db_name.db. <B> extension is .db </B>
 
22. Location: While creating database out of the default location then we use location keyword.
       #### Command
            CREATE DATABASE db_name LOCATION 'dbfs:/storage_path/db_name.db

23. There are two type of table in databricks
    * Managed table: 
      * created in the storage under the database directory, Which is the default case.
      * When we dropped database then metadata and underlying data file also dropped

    * External table
      * created in the storage outside the database directory, we specify by the LOCATION keyword.
      * While dropping table its delete only metadata not underline data file 

24. DESCRIBE EXTENDED table_name - This command shows information like location, table type

25. DESCRIBE DATABASE EXTENDED database_name

26. CTAS: CREATE TABLE AS SELECT * FROM table_name. Do not support manual schema declaration. 
    ####
        CREATE TABLE new_table_name
        COMMENT "Create by Chetan"
        PARTITIONED BY (DOB,PLACE)
        LOCATION '/user/folder_name'
        AS SELECT col1,col2 FROM table_name

#### 27. Constraints:
        There are two type of constraints
          * Not NUL
          * CHECK constraints
       
        Example
             ALTER TABLE table_name ADD CONSTRAINT validat_dob CHECK (date > '2024-01-01') 

#### 28. CLONING
         There are two type of cloning
           * DEEP CLONE - Copied fully data and metadata into target table
               * CREATE TABLE target_table_clone DEEP CLONE source_table_name
             if you run above command again it will sync the incremental data again    

           * SHALLOW CLONE - Quickly copied or execute this command as it will copied only delta transaction log
               * CREATE TABLE target_table_clone SHALLOW CLONE source_table_name

### Note - In either case, changes on clone table will not affect source table data

#### 29. Type of Views

         1. Simple/Store View
            CREATE VIEW view_name AS query

         2. Temporary View
             This session depended view
             CREATE TEMP VIEW view_name AS query

         3. Global Temporary Views
             1. Cluster Scoped view
             2. CREATE GLOBAL TEMP VIEW view_name AS query 
             3. SELECT * from global_temp.view_name

#### Global temporary table not display while use SHOW TABLES command as it is tide Global temp database
        * To display Global tables you can use below command. 
          * It also shows temp table if it is not tight with any database
         
          SHOW TABLES IN global_temp
 
#### 30. When spark session are created
        * Opening new Notebook
        * Restart Cluster
        * Install Python or other package which required to restart
        * Detaching and reattached your notebook to cluster   

#### 31. Reading file from storage. Below command work for well structure file not work properly for .csv. for csv file its extract data as string.
        * SELECT * FROM json.`/path/finle_name.json`
        * SELECT * FROM json.`/path/finle_*.json`
        * SELECT * FROM text.`/path/finle_*.json`

        #### For extracting binary file or image data 
        * SELECT * FROM binaryFile.'/path/finle_*.json'

#### 32. Create table for external file source as CTAS command not allowing to define option  
        CREATE TABLE table_naee (col_name data_type)
        USING data_source
        OPTIONS (key=value)
        LOCATIN = path

        ## Example
           CREATE TABLE table_naee (col_name data_type)
           USING CSV
           OPTIONS (header = "true, delimiter=",")
           LOCATIN = path
    
       ## Example create table using jdbc external database
           CREATE TABLE table_naee (col_name data_type)
           USING JDBC
           OPTIONS (url ="jdbc://...",
                    database = "database.table_name",
                    user = "userName",
                    password = "pws")

#### 33. How to store external data into delta table
         CREATE TEMP VIEW view_name(col1, col2...)
         USING dataSource
         OPTIONS (
                   path = "path",
                   header = "true"
                   delimiter = ","
                 ;)

         then create table by CTAS. So that it load data into databricks.

#### 34. input_file_name()
         SELECT * ,input_file_name() from json.`${d.path}/abc.json`
 
#### 35. Overwrite CTAS table or refresh CTAS table you need to run 
         CREATE OR REPLACE TABLE table_name AS
             SELECT* FROM parquet.`file_path` 

         INSERT OVERWRITE table_name AS
             SELECT* FROM parquet.`file_path` 
         
#### 36. How to display nested json string from table
         SELECT TBL_COL_NAME:json_col1, TBL_COL_NAME:json_col2
         FROM table_name

         you can use from_json(column_name, schema_of_json('') as new_column. It create struct type field

#### 37. explode function
         Use for create separatee row for each element of array column of the table

#### 38. collect_set
         It use for collect unique value. Its work like group by command

#### 39. there are many function like flatten, array_distinct, PIVOT, Filter, Transform

#### 40. DESCRIBE FUNCTION EXTENDED  fun_name
         It shows logic and other parameter value of the function
#### 41. CDC
         CDC is change data capture. 

#### 42. STREAM Data
         Spark streaming is processing data continuously
         
         Input table read:
             streamReadDf = spark.readStream.table("input_table_name")

         Write stream
             streamReadDF.writeStram
                         .trigger(processingTime = "2 minutes")
                         .outputMode("append)
                         .option("checkpointLocation","/path")
                         .table("Output_Table")
         
          * processing every 2 minutes 
          
#### 43. ProcessingTime in streamReadDF.writeStram

|Trigger|Config|Behavior|
|-|-|-|
|Unspecified||Default: processingTime="500ms"|
|Fixed interval|.trigger(processingTime="5 minutes")|Processing data in micro batch at the user specific interval|
|Triggered batch|.trigger(once=True)|Processing all available data in single batch and then stop|
|Triggered micro-batches|.trigger(availableNow=True)|Processing all available data in multiple micro-batches then stop|

#### 44. outputMode in streamReadDF.writeStram
|Mode|Methid|Behavior|
|-|-|-|
|Append (Default)|.outputMode("append")|Only new row appended incrementally |
|Complete|.outputMode("complete")|The target table overwritten with each batch |          

#### 45. checkpoint in streamReadDF.writeStram
         checkpoint is help to identify newly added data into input stream.
         checkpoint can be shared separate stream 

#### 46. guarantees in streamReadDF.writeStram
         * Fault Tolerance
         * Exactly once guarantee
          
         ### Unsupported feature
             Sorting
             Deduplication  

#### 47. Advance method for streaming 
         Windowing
         Watermarking

#### 48. Incremental data loading for stream
         There are two ways to load data
         1. COPY INTO
            It will load source data file from source which is not loaded previously
            
            COPY INTO my_table
            FROM '/path/folder'
            FILEFORMAT = JSON or parquet or CSV
            FORMAT_OPTIONS ('delimiter' = '|',
                            'header' = 'true')
            COPY_OPTIONS('mergeSchema' = 'true')

         2. Auto loader
            its Structure streaming and can process billions of files
            Support real time ingestion 
            Store metadata of discover new file (using checkpoint)
            Exact once guarantee about loading. Fault tolerance 

            * Autoloader work using PySpark API
            spark.readStream
                          .format("cloudFiles")
                          .option("cloudFiles.format",<source_format>)
                          .option("cloudFiles.schemaLocation",<schema_directory>)
                          .load('/path/folder/files')
                    .writeStream
                          .option("checkpointLocation",<checkpoint directory>)
                          .option("mergeSchema","true")
                          .table(<table_name>)


                 spark.readStream
                          .format("cloudFiles")
                          .option("cloudFiles.format","parquet")
                          .option("cloudFiles.schemaLocation","dbfs:/mnt/abc/school_checkpoint")
                          .load('/path/folder/files)
                    .writeStream
                          .option("checkpointLocation","dbfs:/mnt/abc/school_checkpoint")
                          .option("mergeSchema","true")
                          .table("school")

#### Please Note remove checkpoint location if you drop the table

### 49. Multi-Hop Architecture
        Medallion Architecture
        Organized Data in Multi-layered approach

       Its has 3 layers
       1. Bronze - Raw data
       2. Silver - Filtered, cleaned data
       3. Gold - Aggregated data

### 50. How to stop stream active session
    for a in spark.streams.active:
        print("Stream: " , a.id)
        a.stop()
        a.awaitTermination() 
 
### 51. What is DLT table.
        DLT is Delta live table. Its framework to build reliable and maintainable ETL pipeline.
        Its always use LIVE keyword
        
        CREATE OR REFRESH STREAMING LIVE table_name_raw
        COMMENT "write something"
        AS SELECT * FROM cloud_files(<"path">,"parquet", 
                                          map("schema","<column_name> <data type>"))

        CREATE OR REFRESH STREAMING LIVE TABLE cleaned_table_silver (
               CONSTRAINT valid_order_number EXPECT (order is not NULL) ON VIOLATION DROP ROW
               )
        COMMENT "CREATE SILVER TABLE"
        AS
           SELECT * 
           FROM STREAM(LIVE.order_raw) o
           LEFT JOIN LIVE.customer c
              on (o.customer_id = c.customer_id)   
     
#### Constraint violation
|ON VIOLATION|Behavior|
|-|-|
|DROP ROW| Discard record that violated constraint | 
|FAIL UPDATE| pipeline failed if violation constraint|
|OMITTED | Record violation constraint will be inserted and error reported to metrics|

### 52. How to create DLT pipeline workflow
        Go to WF -> Delta Live Table -> create pipeline
        mention following parameter
        * Pipeline Name
        * Notebook library (where you have written code)  
        * Configuration parameter
        * storage location  
        * Target Database name
        * Pipeline Mode
           * Triggered
           * Continuous
### 53. Delta pipeline run mode 
        Development Mode - This mode re-use the cluster once it is created
        Production - This mode create every time new cluster
### 54. DLT events
#####        Info, Warning, Error

### 54. DLT pipeline store data into following directory
        autoloader
        checkpoint
        system - this folder capture all events of the DLT
        tables

### 55. How CDC changes apply on DLT
        APPLY CHANGES INTO LIVE.target_table
        FROM STREAM(LIVE.cdc_feed_table)
        KEYS(<FIELD NAME>)
        APPLY AS DELETE WHEN operation_field ="DELETE"
        SEQUENCE BY sequence_field
        COLUMNS * 

### 56. Data Object and Permissions

        GRANT Privilege ON Object <object name> TO <user group> 

|Object|Scope|         
|-|-| 
|CATALOG| control access to entire data catalog|
|SCHEMA| control access to database|
|TABLE| control access to managed or external table| 
|VIEW| control access to SQL view |
|FUNCTION| control access to function|
|ANY FILE| control access to underline file system|       

| Privilege |Ability|         
|-|-|
|SELECT||
|MODIFY||
|CREATE||
|READ_METADATA||
|USAGE||
|ALL PRIVILEGES||

#### Grant privilege - For grant you must be Databricks admin or Databricks Owner
* Databricks Administrator - All object into the CATALOG and the underline file system
* Catalog Owner - All object in the catalog
* Database owner- all object in the Database
* Table Owner - Only the table owner

### 57. Unity Catalog
        It is centralized governance solution for handling multiple workspace into cloude
        Unity governance for all data and AI Assets
        Unity Catalog  controls
          * User/Group Management
          * UC Metastore
          * Access Control

        SELECT * FROM catalog.schema.table

### 58. Identity in UC
        * User
        * Service Principal
        * Groups

### 59. What is RDD
        RDD : Resilient Distributed Dataset - It is spark abstraction api. RDD is collection of ITEM which distributed on multiple compute node in the cluster which process parallel.

### 60. Apache Spark architecture: There are 3 part
        1. Spark core : which include Python, Java, R, Scala
        2. Spark SQL Engine
           1. Catalyst optimizer : It converts computation query in highly optimize plan
           2. Tungsten : Its responsible for memory management and CPU optimization
        3. Spark SQL : Spark Streaming, Spark ML, Spark Graph and Datafream

### 61. Pricing tyer
        1. Standard
        2. Premium : Costly but Standard and Unity CatLog and other feature 
        3. Trial 14 days

### 64. Cluster Type
        1. All purpose Cluster
        2. Job Cluster  
### 65. Type of Access MODE for cluster
        1. Single User: Only one user access Support 4 language Python, Scala, SQL, , R
        2. Shared : Multiple user access available in Premium. Its provide Process isolation so one user can not see others data. Its support **2 language Python and SQL**
        3. No Isolation Shared : available in Premium and Standard. support 4 Language Python, Scala, SQL, , R

### 66. Type of Databricks Runtime
        1. Databricks Runtime
        2. Databricks Runtime ML
        3. Photon Runtime
        4. Databricks Runtime Light
### 65. Auto termination default value is 120 Minute. Accepted value is 10 to 10000 Minuts
### 66. Cluster Type
        1. Memory Optimize
        2. Compute Optimize
        3. Storage Optimize
        4. General purpose Optimize
        5. GPU Accelerated : use for deep learning model and data process
### 67. Calculate price
        Use url: https://azure.microsoft.com/en-gb/pricing/details/databricks/
        1. No of DBU * Price based on workload = DBU cost
        2. Drive count * Price of VM = Driver Node cost
        3. Worker count * Price of VM = Worker Node cost

**DBU cost + Driver Node cost + Worker Node cost**

### 68. What is Magic command?
        Magic command is used for overwrite default language, Also use for documentation. You can use %sql, %python, %md
       ----------------------------
       %fs ls - use list of file
       ----------------------------
       %sh
       ps <it shows all running process> 

### 69. What are Databricks utility
        Databricks utility help to execute different type of task in single notebook. Some of them are
        1. File System Utility
             dbutils.fs.ls('/')   - all files from root folder
        2. Secrets Utility
        3. Widget Utility
        4. Notebook workflow
  
### 70. How to show help
        dbutils.help()
        dbutils.fs.help() 
        dbutils.fs.help('ls') 

### 71. How to connect ADLS Gen storage to ADB Notebook
        - ADLS need three thing to connect Databricks
            - Storage Access key
            - Shared Access signature (SAS token)
            - Service principal

        - There are 2 type of authentication for Data lake
            - Cluster Scope
            - Session Scope

        - There are other authentication apart from above which call user level authentication
            - AAD authentication (Azure Active Directory) This is deprecated from Databricks runtime 15.0 and recommended Unity Catalog
  
            - Access key setup
               - spark.conf.set("fs.azure.account.key.<Storage_account>.dfs.core.window.net","<Access key>")
               - access the url . abfs[s]://container/@storage_account_name.dfs.core.window.net/folder_path/file_name
      
            - SAS token - You can create SAS token by going on container and click on 3 dot and generate SAS token. And its assign to specific key
               - spark.conf.set("fs.azure.account.key.<Storage_account>.dfs.core.window.net","SAS")
               - spark.conf.set("fs.azure.sas.token.provider.type.<storage_account>.dfs.core.window.net","org.apache.hadoop.fs.azurebfs.sas.FixedSASTokenProvider")
               - spark.conf.set("fs.azure.sas.fixed.token.<storage_account>.dfs.core.window.net",<token>)

           - Service Principal authentication

              You need following 
                1. Register Azure AD application / Service Principal - Each register has unique id which call client or application id. for that go to Azure Active Directory -> App registration -> new registration
                2. Generate secrets/ password for application - go to certificate and secrets
                3. set spark config with App/client id, Directory /Tenant ID & secrets
                4. Assign Role Storage Blob Data Contributor to Data Lake
  
               For Connect to Azure Data Lake Storage Gen2 and Blob Storage
               https://learn.microsoft.com/en-us/azure/databricks/connect/storage/azure-storage#--access-azure-data-lake-storage-gen2-or-blob-storage-using-oauth-20-with-an-azure-service-principal

### 72. How to connect Azure Key vault to Databricks
        1. Azure Key Vault - To create secret 
        2. Databricks Secret Scop - Create databricks secret scop 
              url: Databricks Home page #secrets/createScope
              You need to provide key vault DNS(Vault url) and resource ID 
        3. Access keys in Databricks 
### 73. secret scope list
        dbutils.secrets.listScopes() 
        dbutils.secrets.list(scope = 'scope name') 

### 74. create temp view for stream
        spark.readStream
             .table("bronze")
             .createOrReplaceTempView("bronze_tmp")

### 75. Write Stream
       query = spark.table("order_silver_tmp")
                    .writeStream
                    .option("checkpointLocation","dbfs:/mnt/")
                    .trigger(availableNow = true)
                    .table("order_silver")
  
       query.awaitTermination()

### 76. Read data from table using spark
        (spark.read
                   .table("table_name")
                   .filter("field_name='condition'")
                   .count(*)
          ) 

### 77. drop duplicate data from frame
        json_schema = "order_id STRING, order_timestamp Timestamp, books ARRAY<STRUCT<book_id STRING,quantity BIGINT>>"

        total = (spark.read
                   .table("table_name")
                   .filter("field_name='condition'")
                   .select(F.from_json(F.col("value").cast("string"),json_schema).alias("v"))
                   .select("v.*")
                   .dropDuplicates(["order_id","order_timestamp"])
                   .count(*)
          )
        print(total) 

### 78. How to execute micro batch sql query
        microbatchDF.createOrReplaceTempView("table or view name")
        microbatchDF.sparkSession.sql(sql_query)

### 79. What is CDF
        CDF is change Data feed. Automatically generates CDC for Delta Tables
        ### Show Query changes
            Select * from table_changes('table_name',start_version,[End_version])   
      
        ### Enabling CDF
            ALTER TABLE MYtable SET TBLPROPERTIES (delta.enableChangeDeltaFeed = true)
            ### For all new tables you can set at notebook level or cluster
                spark.databricks.delta.properties.defaults.enableChangeDeltaFeed = true 
            if u run VACUUM on table it will delete CDF data also 
          
       > Three column include in table 
         1. _change_type
         2. _commit_version
         3. _commit_timestamp 

### 80. Static join.
        * It will create only result table.
        * It consider stream data with static data which is available in static table

### 81. Permission on Workflow/ JOB
          * Is Owner
          * Can Manage run
          * Can View
          * Can Manage

### 82. Dynamic View COLUMN LEVEL
        CREATE OR REPLACE VIEW myView
               SELECT customer_id
                      CASE WHEN is_member('admin_demo') THEN email
                           ELSE 'REDACTED'
                           EDN as email
               FROM tableName         
### 83. Dynamic ROW LEVEL
        SELECT * FROM myTable
        WHERE CASE WHEN is_member('admin_demo') THEN TRUE
              ELSE country  = "France" 
              END
        
        It shows only France data in case user is not part of the group.

### 84. Permission type for cluster
        Can manage : manage permission 
        Can Restart:
        Can attach to :    

### 85. .withWatermark : 
pyspark.sql.DataFrame.withWatermark function allows you to only track state information for a 
         window of time in which we expect records could be delayed.

        >> .withWatermark("order_timestamp", "30 minutes")

### 86. Auto Compaction
Auto Compaction occurs after a write to a table has succeeded to check if files can further be compacted; if yes, it runs an OPTIMIZE job without Z-Ordering toward a file size of 128 MB. 

### 87. Auto loader
Auto loader monitors a source location, in which files accumulate, to identify and ingest only new arriving files with each command run. While the files that have already been ingested in previous runs are skipped.

### 88.
Non-time-based **window operations** are not supported on streaming DataFrames. 
They need to be implemented inside a **foreachBatch **logic instead.

### 89. Statistics capture
Delta Lake automatically captures statistics in the transaction log for each added data file of the table. 

Total number of records

1. Minimum value in each column of the first 32 columns of the table1. 

2. Maximum value in each column of the first 32 columns of the table

3. Null value counts for in each column of the first 32 columns of the table

These statistics are leveraged for data skipping based on query filters.

### 90. Owner Ship
Groups can not be owners of Databricks jobs. The owner must be an individual user.

### 91. Lifecycle events
Lifecycle events of the cluster are not part of Ganglia UI.