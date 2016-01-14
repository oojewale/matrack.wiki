
   Allowed field types for model properties are: 

     1. int - for all integer type numbers
  
     2. str - for string
  
     3. date - for dates
  
     4. time - for time.
  
  **IMPORTANT:** Our sample model for this documentation is `Task`

  All models inherit from BaseModel. Every model should have model properties or fields passed to the property method in the form:

  `property :task_id, :int`

  Stating that the property name is task_id and the column type is integer. Any other model property attribute can be passed to the property method after the column type as a hash in the form:

  `property :task_id, :int, primary_key: true`

  Each property should be passed to the property method on a different line and a fresh method call. Therefore, if another property "name" is to be declared, it could be done as:

  `property :task_name, :str`

  Our model now looks like:

  `property :task_id, :int, primary_key: true`
  `property :task_name, :str`

  After all properties are declared we must call the `create_table` method.
 
 **NOTE:** All of these would be generated if we use the [model generator] (https://github.com/andela-oojewale/matrack/wiki/Generators)

  ## ORM Methods
  * Create - Can be used in the form below:

    `Task.create(name: "task_nasme", done: true)`
 
  This method is called on the model object and accepts hashes of model properties as parameters as in the format above.

  * All - Can be called on the model object to get all instances of the object from the database, i.e all the rows in the table. Can be used in the form:

    `Task.all`

  * Find - Accepts the a parameter which must be the id of the particular row to be fetched from the DB table. Should be used as:

     `Task.find(3)`

  * Last - Fetches the last row from the table. E.g
    
     `Task.last`

  * First - Fetches the first row from the table. E.g

     `Task.first`
  

  * Limit - This is quite different from active record limit as it can be called directly on the model object but not in a chain of methods. Fetches the number of rows specified as a parameter. E.g

     `Task.limit(5)`

  * Find_by - Fetches the row that the specified name and value passed as parameters. E.g

     `Task.find_by(name, "your_name")`

   This should only be used to fetch by one table attribute. Use the `find_cols` method if you want to find by more than one table attribute.

  * Find_cols - Fetches the row that has the specified attributes and values. This method takes a hash. E.g

     `Task.find_cols(firstname: "name", lastname: "nick")`

  * Destroy - Deletes the record with the specified ID. E.g
     
    `Task.destroy(4)`

  * Destroy_all - deletes all records from the table. E.g
     
     `Task.destroy_all`

  * Count - returns the number of items in the table. E.g
     
     `Task.count`

  * Update - updates the row with the specified id. Sets the specified attributes to the specified values. E.g

    `Task.update(5, title: "updated task again", done: true)`

 ## Model instance method
  
  * New - creates an instance of the Model object. E.g
     
     `task = Task.new`
   
    This allows model properties to be assigned values via the model instance. E.g

   `task.name = clean`

   `task.done = true`

  * Save - stores the newly create object in the DB.  E.g

     `task.save`

  ## Password Encoding
    
   If you one of the properties of a table is a password and you want Matrack to automatically encode it. Use the keyword `password` as the property name. This automatically hashes every input into this field. Values that need to be matched with the password from controllers can be passed to the authenticate method. E.g
  
   `authenticate("my_password")`  
  

  
  


