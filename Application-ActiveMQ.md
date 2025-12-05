
We assume for this example that an Apache ActiveMQ server is running on your localhost on default port 61616, with a queue called "myq1".


# Example Workflow: Enqueue and Dequeue Message with Apache ActiveMQ

### Mapping
* Output: xact.queue.admin.ActiveMQConfig
* Attribute Mappings:
  * Name (external queue) := "myq1"
  * Hostname := "localhost"
  * Port := "61616"

### Mapping
* Input: xact.queue.admin.ActiveMQConfig
* Output: xact.queue.ActiveMQ
* Attribute Mappings:
  * Queue Config Type := input ActiveMQ

### Mapping
* Output: xact.queue.CorrelationId
* Attribute Mappings:
  * correlationId := "new-correlation-id-1"

### Mapping
* Output: xact.queue.QueueMessage
* Attribute Mappings:
  * Message := "My Test Queue Message 1"

### Mapping
* Output: xact.queue.EnqueueOptions

### Service Call
* xact.queue.ActiveMQ -> Enqueue (with Options)

### Mapping
* Output: xact.queue.enums.Dequeue

### Mapping
* Input: xact.queue.CorrelationId
* Input: xact.queue.enums.Dequeue
* Output: xact.queue.DequeueOptions
* Attribute Mappings:
  * Identification := input CorrelationId
  * Dequeue Mode := input Dequeue

### Service Call
* xact.queue.ActiveMQ -> Dequeue Synchronously (with Options)
