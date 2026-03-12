

## Configuration

For the examples below to work, a connection pool with the correct connection parameters for the Oracle database you want to access has to be configured in the Xyna Factory.

This can be done with the following CLI command (replace placeholders with appropriate values):

    ./xynafactory.sh addconnectionpool -connectstring <Oracle-DB-JDBC-Connect-String> -name <name-of-the-pool-to-create> -size 5 -type Oracle -user <Oracle-DB-User> -password <Oracle-DB-Password>


## Example workflow: Enqueue and Dequeue

### Mapping
* Output: xact.queue.admin.OracleAQConfig
* Attribute Mappings:
  * Name (external queue) = \<queue-name-on-Oracle-DB>
  * Connection Pool Name = \<pool-name (see above)>
  * Name (unique).Name = ""
  * DB Connection Data.Username = null

### Mapping
* Input: xact.queue.admin.OracleAQConfig
* Output: xact.queue.OracleAQ
* Attribute Mappings:
  * Queue Config Type = OracleAQConfig
  
### Mapping
* Output: xact.queue.QueueMessage
* Attribute Mappings:
  * Message = \<your-message>
  
### Mapping
* Output: xact.queue.CorrelationId
* Attribute Mappings:
  * correlationId = \<arbitrary-correlation-id>
  
### Mapping
* Output: xact.queue.EnqueueOptions (= empty object)

### Service Call
* xact.queue.OracleAQ.Enqueue (with Options)

### Mapping
* Output: xact.queue.enums.Remove (= empty object)

### Mapping
* Input: xact.queue.CorrelationId
* Input: xact.queue.enums.Remove
* Output: xact.queue.DequeueOptions
* Attribute Mappings:
  * Dequeue Mode = Remove
  * Identification = CorrelationId
  
### Service Call
* xact.queue.OracleAQ.Dequeue Synchronously (with Options)


If you execute the workflow, you should see that your message is enqueued and then dequeued again from the Oracle-DB-queue successfully.

