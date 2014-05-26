Developer Getting Started
----------
- [Concepts](https://github.com/DoSomething/message-broker/wiki/Development-How-To)
- [Development Tools](https://github.com/DoSomething/message-broker/wiki/Development-Tools-and-Setup)
- [RabbitMQ Tutorials](http://www.rabbitmq.com/getstarted.html) :+1: (if you read anything, read these)
- [RabbitMQ loves settings](https://github.com/DoSomething/message-broker/wiki/Development-Settings)

Concepts
====
The Message Broker system consists of decoupled applications that are either producers or consumers of a RabbitMQ exchange. Messages are never sent directly to a queue but rather to an exchange which takes care of distribution of the message.

An exchange will have one more queues attached to it. Each queue receives a copy of a message depending on the type of exchange and the binding keys that attach the queue.  It's possible that a message will be delivered to one, all or specific queues attached to the exchange.  

A producer application sends a message to an exchange. Depending on the `routingKey` defined when the message is sent the message will get directed to certain queues based on the `bindingKey` assigned to the exchange<->queue(s).

A consumer application responds to entries from a specific queue. Depending on the settings of the queue, the message can be "acked" (acknowledged) once the consumer is done processing the entry. There are currently two types of consumer applications in the Message Broker system:
- Cron (Jenkins managed) consumers that process queue entries in batches based on the contents of a queue at the time the process is initiated.
- Continuous (deamon process) where the consumer sits idle as a blocked process waiting for an entry in the queue to arrive. Once the entry is done processing the application returns to a blocked state waiting for the next queue entry.

All producers and consumers have their own git-hub repository. The naming convention is mbp (Message Broker Producer) or mbc (Message Broker Consumer) followed by dash / name combinations to describe the functionality of the application. For example " mbp-user-event" where the application is a producer for user events (birthday, anniversary, 13th birthday).
- [Producers](https://github.com/DoSomething/message-broker/wiki/Producers)
- [Consumer](https://github.com/DoSomething/message-broker/wiki/Consumers)