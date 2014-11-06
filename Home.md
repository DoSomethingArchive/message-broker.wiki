### Index
- [Introduction](https://github.com/DoSomething/message-broker/wiki#message-broker)
  - [Systems of functionality](https://github.com/DoSomething/message-broker/wiki/Systems)
    - User Events
    - User Digest
    - User Import
- [Config](https://github.com/DoSomething/message-broker/wiki/Config)
- [SysOps](https://github.com/DoSomething/message-broker/wiki/SysOps)
- [Development-Roadmap](https://github.com/DoSomething/message-broker/wiki/Development-Roadmap)
- [Message Broker PHP Object Library](https://github.com/DoSomething/messagebroker-phplib) - shared by producers and consumers
- [Producers](https://github.com/DoSomething/message-broker/wiki/Producers)
- [Consumers](https://github.com/DoSomething/message-broker/wiki/Consumers)
  - [MailChimp Details](https://github.com/DoSomething/message-broker/wiki/MailChimp) (service)
  - [Mandrill Details](https://github.com/DoSomething/message-broker/wiki/Mandrill-(service)) (service)
- [User API](https://github.com/DoSomething/mb-users-api)
- Monitoring
  - [StatHat Monitoring](https://github.com/DoSomething/message-broker/wiki/StatHat-Tracking): Near real time collection of counters at key points in the Message Broker applications (Producers and Consumers)
  - [Heart Beat Monitoring](https://github.com/DoSomething/message-broker/wiki/Heartbeat): Cron based submissions of real time test transactions resulting in end to end tests on regular intervals.
    - [mbp-heartbeat](https://github.com/DoSomething/mbp-heartbeat)
    - [mbc-heartbeat](https://github.com/DoSomething/mbc-heartbeat)
- [Troubleshooting](https://github.com/DoSomething/message-broker/wiki/Troubleshooting)
- [Developer Getting Started](https://github.com/DoSomething/message-broker/wiki/Development-How-To)
- [User Imports from CSV](https://github.com/DoSomething/message-broker/wiki/User-importing)

##Message Broker
A system to manage communication / messages sent to DoSomething.org members.
The system is loosely coupled between producers:

- Drupal 7 websites, New and Old world: http://dosomething.org
- Other web applications

and consumers that issue email requests to vendors. Currently supporting:

- Mandrill: https://mandrillapp.com
- MailChimp: http://http://mailchimp.com

[RabbitMQ](http://www.rabbitmq.com)is used to manage the communication between the producer and
consumers. RabbitMQ acts as a communication bus that uses the [AMQP](http://amqp.org)
protocall. AMQP is an open, general-purpose protocol for messaging. 
- [AMQP 0-9-1 Model Explained](https://www.rabbitmq.com/tutorials/amqp-concepts.html)

##[Development Road Map](https://github.com/DoSomething/message-broker/wiki/Development-Roadmap)
https://raw.githubusercontent.com/DoSomething/message-broker/master/resources/0.5.0-Newman-140526.jpg (click for larger image)
![0.5.0](https://raw.githubusercontent.com/DoSomething/message-broker/master/resources/0.5.0-Newman-140526.jpg)