1. List of folder 
   * %fs ls '/databrciks-datasets'

2. dbutils
   1. dbutils.help() - to get help related to utils command
   1. dbutils.fs.help() - Display list of file system related command 

#### 3. use for loop for list of files
       for files in dbutils.fs.ls('databricks/foldername'):
          print(files)
          print(files.name)   -See individual attribute