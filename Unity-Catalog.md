### 1- Unity catelog is not supported
    Single tenant in AWS also its support premium and above plan. Its wont support to standard plan

### 2- Cloud account access
    AWS - S3 bucket, IAM role and policy
    Azure -  Block storage Gen2, IAM role and policy, service principal
    GCP - Bucket and Service account

### 3- Migration of unit  Catalog
     * Migration is 2 type, In place and Parallel
     * You need Databricks all purpose single user cluster with runtime equivalent DBR 15.1 or greater  
     * Web terminal app with CLI access
     * Databricks CLI version installed (0.219.0)
     * API credential access to upgrade target workspace
     
     ### Launch the ADB CLI in your Web terminal  
         * Go to compute then navigate to APPs then click on Web Terminal

     ### Configure Databricks Authentication
         1. You can skip in case your cluster is running runtime 15.1 
         2. targeting the same workspace where cluster is running
         3. Run command: databricks configure
           When prompted just provide target workspace url (host name  only)
   
     ### Preparing compute environment
         > apt-get update
         > apt install -y python3.10-venv
         > unset DATABRICKS_RUNTIME_VERSION

### 4- Configured the UCX
       > databricks labs install UCX

### 5- Command
       > SHOW CATALOGS
       > DESCRIBE CATALOG catalog_name
       > GRANT USE CATALOG ON CATALOG <catalog name> TO `account_user` 
       > SHOW GRANTS ON CATALOG <catalog name>
       > REVOKE USE CATALOG ON CATALOG <catalog name> FROM `account_user` 
       Changing ownership
       > ALTER CATALOG <catalog name> SET OWNER TO `principal`
      > DROP CATALOG <catalog name>  cascade
### 6- Table upgrade option in unit Catalog
       * External cloud storage
           1. It use sync command. Its not copy the data it copy just metadata from source to UC
           2. You need to register external storage with UC using below method
              > storage credential
              > external location
       * DBMS mount
       * DBFS root : UC is not allowing to reside table data through DBFS root

### 7. Sync
       > CREATE SCHEMA IF NOT EXISTS uccatalog.db_name
       > sycn schema uccatalog.db_name from hive_metastore.external_schema DRY RUN

### 8. How to migrate managed table into UC
       > set spark.databricks.sync.command.enableManagedTable = true
       > sycn schema uccatalog.db_name from hive_metastore.external_schema DRY RUN
       > create table uccatalog.db_name.table_name CLONE hive_metastore.schema.table_name 

Please Note CLONE work for delta table only

### 9. DLT pipeline upgrade for UC
       Pipeline must be re-created 
       Can not publish to Hive metastore
       Jars are not supported
       External location are not supported
       Single-node cluster is not supported in DLT in UC
       Table can be only queried from sql where house or shared cluster

### 10. Where can u find open project risk
        The issue Risk Changes tab of the migration plan and status tracker

### 11. Minimum and maximum number of metastore in UC
        The minimum and maximum number of metastore are both one for each cloud region used 
        other wise u need to take approval from UC product team

### 12. Which Unity Catalog user role can assign metastores to workspaces?   
        Account Admin

### 13. How do you generate UCX assessment data for UCX upgrade planning?
        Trigger the assessment job installed as part of UCX and then review the dashboard created to see 
        Tables and Views and their recommended upgrade method.

### 14. Users are upgraded on activation of Unity Catalog, but implementers will have to upgrade groups and SSO connectivity manually.

### 15. Customer who needs their data available across multiple cloud regions. How can this be accomplished with Unity Catalog?
        Use Databricks-managed Delta Sharing and register tables from remote metastore in the local metastore where they will appear as read-only.

### 16. Hot to update UC for idp managed user in databricks customer
        1. Create the new SCIM connection at the account level. 
        2. Disable Workspace SCIM connectivity 
        3. Create needed groups at the Account Level. 
        4. Run UCX workflow to upgrade groups. 
### 17. What cluster you will use for ML
        Single user, interactive cluster.
### 18. UC can run only on following condition
        * Single-user or shared access mode.
        * DBR version greater than or equal to 10.x
### 19. How do you set a default catalog for all queries executing in a given workspace?
        Workspac setting
### 20. Where is the best place to store your checkpoints when upgrading streaming workflows to Unity Catalog?
        A Volume
### 21. What is the major obstacle for upgrading a customer's existing DLT pipelines that requires them to be rebuilt during the upgrade?
        The pipeline's storage setting cannot be changed after the DLT pipeline is created.



### 14
       
       






