A listing of common errors.

- Invalid credentials for RabbitMQ user/vhost
```
Fatal error: Uncaught exception 'PhpAmqpLib\Exception\AMQPRuntimeException' with message 
'Error reading data. Received 0 instead of expected 1 bytes' in 
/Users/darrenlee/Sites/message-broker/mbp-user-digest/vendor/videlalvaro/php-amqplib/PhpAmqpLib/Wire/IO/StreamIO.php on line 50
```
- message_broker_producer.module (Drupal module) returns error when an action that should result in a Message Broker transaction:
```
Failed to create Message Broker library...
```
Typically this means messagebroker-phplib is out of date and needs to be rebuild via Composer.
