> [Wiki](https://github.com/DoSomething/message-broker/wiki) : **Development How To**
***
- [Concepts](https://github.com/DoSomething/message-broker/wiki/Development-How-To)
- [Development Tools](https://github.com/DoSomething/message-broker/wiki/Development-Tools-and-Setup)
- [DoSomething RabbitMQ Management Interface](http://10.241.0.14:15672)
- [RabbitMQ Tutorials](http://www.rabbitmq.com/getstarted.html) :+1: (if you read anything, read these)
- [RabbitMQ loves settings](https://github.com/DoSomething/message-broker/wiki/Development-Settings)
- [Connecting from PHP](https://github.com/DoSomething/message-broker/wiki/Development-Connecting-PHP) (Laravel)

Concepts
====
The Message Broker system consists of decoupled applications that are either producers (mbp-...) of a RabbitMQ exchange or consumers (mbc-...) of a RabbitMQ queue. Messages are never sent/produced directly to a queue but rather to an exchange which takes care of distribution of the message to one or more queues subscribing to the exchange.

An exchange will have one or more queues attached to it. Each queue receives a copy of a message depending on the type of exchange and the binding keys that attach the queue -> topic, direct, etc.  It's possible that a message will be delivered to one, all or only specific queues attached to the exchange.  

A producer application sends a message to an exchange. 
- In the case of a "direct" exchange, all queues that connect with a "tag" will get the messages sent to the exchange with the same "tag". 
- In the case of a "topic" exchange, depending on the `routingKey` defined when the message is sent the message will get directed to certain queues based on the `bindingKey` assigned to the exchange<->queue(s).

A consumer application responds to entries from a specific queue. Depending on the settings of the queue, the message can be "acked" (acknowledged) once the consumer is done processing the entry to ensure the queue entry can safely be removed from the queue and not reprocessed. There are currently two types of consumer applications in the Message Broker system:
- [Cron (Jenkins managed)] (https://jenkins.dosomething.org/view/Message%20Broker/) producers and consumers that create / process queue entries in batches based on the contents of a queue at the time the process is initiated. 
- Continuous (deamon process) where the consumer sits idle as a blocked process waiting for an entry in the queue to arrive. Once the entry is done processing the application returns to a blocked state waiting for the next queue entry.

Producers and consumers are in separate repositories based on their base language:
- [**PHP** - messagebroker-ds-PHP](https://github.com/DoSomething/messagebroker-ds-PHP)
- [**node.js** - messagebroker-ds-node](https://github.com/DoSomething/messagebroker-ds-node)

The naming convention is mbp (Message Broker Producer) or mbc (Message Broker Consumer) followed by dash / name combinations to describe the functionality of the application. For example " mbp-user-event" where the application is a producer for user events (birthday, anniversary, 13th birthday).