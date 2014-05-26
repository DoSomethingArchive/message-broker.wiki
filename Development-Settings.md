>> [Developer Getting Started](https://github.com/DoSomething/message-broker/wiki/Development-How-To)

All producers and consumers include the `mb-settings.inc` and `mc-secure-settings.inc` files. 
```
require __DIR__ . '/mb-secure-config.inc';
require __DIR__ . '/mb-config.inc';
```
If a producer or consumer tries to connect to an existing exchange/queues with settings that are different than what was used to create the exchange/queue the connection will be refused.

Reviewing any of the producers or consumers there is always code that establishes the connection to RabbitMQ and the desired exchange/queue(s) using settings from the two common settings files. The configuration settings are passed to the Message Broker with settings in an array format (example from mbc-user-event_birthday): 
```
$config = array(
  'exchange' => array(
    'name' => getenv("MB_USER_EVENT_EXCHANGE"),
    'type' => getenv("MB_USER_EVENT_EXCHANGE_TYPE"),
    'passive' => getenv("MB_USER_EVENT_EXCHANGE_PASSIVE"),
    'durable' => getenv("MB_USER_EVENT_EXCHANGE_DURABLE"),
    'auto_delete' => getenv("MB_USER_EVENT_EXCHANGE_AUTO_DELETE"),
  ),
  'queue' => array(
    array(
      'name' => getenv("MB_USER_EVENT_BIRTHDAY_QUEUE"),
      'passive' => getenv("MB_USER_EVENT_BIRTHDAY_QUEUE_PASSIVE"),
      'durable' => getenv("MB_USER_EVENT_BIRTHDAY_QUEUE_DURABLE"),
      'exclusive' => getenv("MB_USER_EVENT_BIRTHDAY_QUEUE_EXCLUSIVE"),
      'auto_delete' => getenv("MB_USER_EVENT_BIRTHDAY_QUEUE_AUTO_DELETE"),
      'bindingKey' => getenv("MB_USER_EVENT_BIRTHDAY_QUEUE_BINDING_KEY"),
    ),
  ),
  'routingKey' => getenv("MB_USER_EVENT_BIRTHDAY_ROUTING_KEY"),
);
$settings = array(
  'stathat_ez_key' => getenv("STATHAT_EZKEY"),
);
```
**Note**:
- `bindingKey` value which is used to bind the queue to an exchange. Depending on the exchange type the `bindingKey` can be a specific key or follow a pattern to direct copies of the submitted message.
- 'routingKey' value which is attached to a message submission to direct which queue via the exchange to send the message to. The 'routingKey' value can be changed at any point in the script process to change where messages are distributed by the exchange.

Optional consume settings can be used with consumer applications to manage how message are consumed from a queue. For example setting `no_ack` (no acknoldgement) to 0 results in a message being held in a queue until the consumer sends a `sendAck($payload)` telling the queue that the message has been successfully processed. If a `sendAck()` is not sent the message will be requeued when the consumer process ends.

Typical consume settings (ex from mbc-transactional-email) look like:
```
$config = array(
  ...
  'consume' => array(
    'consumer_tag' => getenv("MB_TRANSACTIONA_CONSUME_TAG"),
    'no_local' => getenv("MB_TRANSACTIONA_CONSUME_NO_LOCAL"),
    'no_ack' => getenv("MB_TRANSACTIONA_CONSUME_NO_ACK"),
    'exclusive' => getenv("MB_TRANSACTIONA_CONSUME_EXCLUSIVE"),
    'nowait' => getenv("MB_TRANSACTIONA_CONSUME_NOWAIT"),
  ),
  ...
```
