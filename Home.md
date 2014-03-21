### Index
- [Config](https://github.com/DoSomething/message-broker/wiki/Config)
- [SysOps](https://github.com/DoSomething/message-broker/wiki/SysOps)
- [Development-Roadmap](https://github.com/DoSomething/message-broker/wiki/Development-Roadmap)
- [Producers](https://github.com/DoSomething/message-broker/wiki/Producers)

### Outline
The DoSomething Message Broker system consists of:
* **Message Broker Producers**
  * [Message Broker Producer](https://github.com/DoSomething/message_broker_producer) (Drupal Module) https://github.com/DoSomething/message_broker_producer
      * Currently in use on both the old and new world DoSomething Drupal sites.
  * MailChimp Unsubscribe Web Hooks Producer  (0.3.0)
* **Message Broker Consumers**
  * https://github.com/DoSomething/message-broker
  * Standalone scripts to consume entries in the RabbitMQ queues
    * **Consumer - Transactionals** (0.1.2)
      * Standalone scripts to consume entries in the transactional queue and send requests to Mandrill
    * **Consumer - Email Unsubscribes** (0.3.0)
* **Message Broker PHP Object Library** (shared by producers and consumers)
  * https://github.com/DoSomething/messagebroker-phplib
* [**config.inc**](https://sites.google.com/a/dosomething.org/tech/server/sensitive-config-variables/message-broker?pli=1) - environment variables (DoSomething password protected)

message-broker v0.1.2
==============

A system to manage communication / messages sent to DoSomething.org members.
The system is loosely coupled between producers:

- Drupal 7 websites, New and Old world: http://dosomething.org
- Other web applications

and consumers that issue email requests to vendors. Currently Mandrill is the
only vendor for sending messages that's supported:

- Mandrill: https://mandrillapp.com

[RabbitMQ](http://www.rabbitmq.com)is used to manage the communication between the producer and
consumers. RabbitMQ acts as a communication bus that uses the [AMQP](http://amqp.org)
protocall. AMQP is an open, general-purpose protocol for
messaging.

- [Development Road Map](https://github.com/DoSomething/message-broker/wiki/Development-Roadmap)


Message Broker Producers
=================

* **[Producer - Transactionals](https://github.com/DoSomething/message-broker/wiki/Producer---Transactionals-(Drupal))** (Drupal) (0.1.2)
  A dripal 7.x module that provides producer access to the Message Broker system.
  * https://github.com/DoSomething/message_broker_producer
  * Wrapper function for Object Library calls
  * Simple administration page for authentication details

**Requirements**:
Message Broker PHP Library - https://github.com/DoSomething/messagebroker-phplib

* **[Producer - Email Unsubscribe](https://github.com/DoSomething/message-broker/wiki/Producer-Email-Unsubscribe-(Drupal)---v0.2.0)** (Drupal) (0.2.0)
  via MailChimp webhooks pointing at endpoint / callback
* **Producer - Email Unsubscribes** (0.2.0+)
  Replaces Drupal module with stand alone script (node.js??)
* **Producer - Digest** (0.2.0+)

**Other Producers** (future)
* 90 Day Registration
* Yearly Anniversary
* Birthday

Message Broker Consumers
=================
* **Consumer - Transactionals** (0.1.2)
* **Consumer - Email Unsubscribe** (0.2.0+)
* **Consumer - Digest** (0.2.0+)