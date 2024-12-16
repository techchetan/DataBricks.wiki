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






