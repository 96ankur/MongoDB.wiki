```
                                                                ______
                                        DATA                    |    |
    client(e.g shell)<-----> Mongodb <----> Storage  <------>   | DB |  Read + Write Data in Files (slow)
                            (server)         Engine             |____|
                                            ^ ^  ^
                                            | |  |    
                                            | |  |           
                            Data on ________| |  |____ memory 
                              Disk            |       
                                              |
                                            Journal
```

- A journal is like a TODO list that storage engine use to make a list of task that needs to be done. When we perform write operation on DB then storage engine make it a task and add it to the journal.
- Storage engine does that because writing into the database is a performance heavy task, whereas adding in journal is like adding a line that describe the task.
- Adding a to-do in journal is faster as compared to storing data into the database
- We can use an option in insertOne():
```     
         {w:1, j:undefined}     w ---> it defines the number of instances of mongodb (default value is 1)
                                j ---> it is related to the journal
```
- When **j** is `undefined` or `false` then journal is not getting used
- When **j** is `true`, this means that mongodb server will only acknowledge when the wtire operation is added to the journal.

    `{w:1, wtimeout: 200, j:undefined}  wtimeout  ---> it is the timeframe that is given to the  mongodb server
                                                                          to report a success.`

**Using journal take longer time because server takes time to store in the journal but it is more secure**

`E.g db.persons.insertOne({name: "Chris", age:40}, {writeConcern: {w: 0, j: true, wtimeout: 200}});`

- j -> true gives acknowledgment when all the specified instances (value of w) have written to their journal
wtimeout => This option specifies a time limit, in milliseconds, for the write concern. wtimeout is only applicable for w values greater than 1.

**NOTE: WRITE CONCERN IS ALL APPLICABLE TO UPDATES AND DELETES**

### ATOMICITY OF WRITE OPERATION
-   Mongodb guarantees atomicity of transaction which means the transaction either succeeds as a whole or it fails. Therefore, if a transaction fails then the whole transaction is rollback.

**But this atomicity is not guaranted in `.insertMany()`. atomicity is guaranted with only one document not with arrays of documents.**