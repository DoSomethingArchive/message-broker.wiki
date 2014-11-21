> [Wiki](https://github.com/DoSomething/message-broker/wiki) : [Development How To](https://github.com/DoSomething/message-broker/wiki/Development-How-To) : **Development Connecting PHP**
***


**1. composer.json**
```
{
    "require": {
        "DoSomething/messagebroker-phplib": "0.1.*",
    },
}

```
**2. $credentials**
```
  $credentials = array (
    'host' => getenv('RABBITMQ_HOST') ? getenv('RABBITMQ_HOST') : 'localhost',
    'port' => getenv('RABBITMQ_PORT') ? getenv('RABBITMQ_PORT') : '5672',
    'username' => getenv('RABBITMQ_USERNAME') ? getenv('RABBITMQ_USERNAME') : 'guest',
    'password' => getenv('RABBITMQ_PASSWORD') ? getenv('RABBITMQ_PASSWORD') : 'guest',
    'vhost' => getenv('RABBITMQ_VHOST') ? getenv('RABBITMQ_VHOST') : '',
  );
```
See **mb-secure-config.inc** in [Tech wiki](https://sites.google.com/a/dosomething.org/tech/server/sensitive-config-variables/message-broker) for details on enviroment variable settings. Also note the prefered option of using **mb-secure-config.json** also detailed in the Tech wiki.

**3. $config**
```
  $config = array(

    // Exchange options
    'exchange' => array(
      'name' => getenv("MB_EVENT_APPLICATIONS_EXCHANGE"),
      'type' => getenv("MB_EVENT_APPLICATIONS_EXCHANGE_TYPE"),
      'passive' => getenv("MB_EVENT_APPLICATIONS_EXCHANGE_PASSIVE"),
      'durable' => getenv("MB_EVENT_APPLICATIONS_EXCHANGE_DURABLE"),
      'auto_delete' => getenv("MB_EVENT_APPLICATIONS_EXCHANGE_AUTO_DELETE"),
    ),

    // Queue options
    'queue' => array(
      array(
        'name' => getenv('MB_EVENT_APPLICATIONS_QUEUE'),
        'passive' => getenv('MB_EVENT_APPLICATIONS_QUEUE_PASSIVE'),
        'durable' => getenv('MB_EVENT_APPLICATIONS_QUEUE_DURABLE'),
        'exclusive' => getenv('MB_EVENT_APPLICATIONS_QUEUE_EXCLUSIVE'),
        'auto_delete' => getenv('MB_EVENT_APPLICATIONS_QUEUE_AUTO_DELETE'),
        'bindingKey' => getenv('MB_EVENT_APPLICATIONS_ROUTING_KEY'),
      ),
    ),

    // Routing key
    'routingKey' => getenv('MB_CGG_VOTE_ROUTING_KEY'),
  );
```
**Routing Key**: It's possible for the application to use the supplied `routingKey` value or to adjust what key is sent with a message to control what functionality is triggered within the consumers attached to the `MB_EVENT_APPLICATIONS_EXCHANGE`. Examples for the Celebrities Gone Good (CGG) application:
- `event.cgg.registration`
- `event.cgg.vote`

**4. Connect**:
```
  $mb = new MessageBroker($credentials, $config);
```

**5. Construct message payload**:
```
$payload = (
  'email' => 'example@example.com',
  'mobile' => '123-456-7890',
);
```

**6. Send message**:
```
  $payload = serialize($payload);
  $mb->publishMessage($payload);
```