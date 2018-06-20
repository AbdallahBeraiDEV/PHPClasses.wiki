# PHPClasses (User Documentation)
PHPClasses Is a PHP OOP project in which all known entities and processes in the Web are expressed through classes 
***
## Database Class : 
Database Class content 13 Methods : 
For More details, please consult the documentation
### getSettings() **deprecated Method**
> * **This method is use for Login information database.**
> * `$dbHost` is the HOST that you use, if you use a local webserver like xampp, appserve, or wampp, you can set value : 'localhost' 
> * `$dbUser` is your identification name in SQL server , if you use a local webserver like xampp, appserve, or wampp, you can set value :'root'
> * `$dbPass` is your password in SQL server , if you use a local webserver like xampp, or wampp, let an empty value :'',  if you use a appserve application, you should use value that you entred in instllation 
> * `$dbName` is the database name, the class allows just one connection on the database
> * **This method return an array**
### connect()
* Connect To The DataBase.
* You can use this method directly
### query($query)
* Executes a database query.
* You don't need connection to the database, the connection will be established automatically 
* SQLi query search on the database.
### escapeString($query)
* Escape strings for a database query.
* SQLi query search on the database.
### numRows($result)
* Get number of rows in database as return.
* The result of seaching on the database.
### lastInsertedID($conn)
* Get last Inserted ID in the database.
* `$conn` = The result of connection with database.
### fetchArray($result, $resultType)
* Gets array of query results.
### fetchAll($result, $resultType)
* Fetches all result rows as array.
* The result of seaching on the database.
* `"MYSQLI_ASSOC"` is default value, you can change it.The possible values for this parameter are the constants `MYSQLI_NUM`, and `MYSQLI_BOTH`.
### fetchAssoc($result)
* Get query using assoc method.
### fetchRow($result)
* Get a result row as an enumerated array.
### freeResult($result)
* Free all MySQLi result memory.
### close()	
* Closes the database connection.
* You can use this method directly
### sql_error()
* Repporting errors in the database
* You can use this method directly