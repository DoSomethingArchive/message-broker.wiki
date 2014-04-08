### Index
- [Config](https://github.com/DoSomething/message-broker/wiki/Config)
- [SysOps](https://github.com/DoSomething/message-broker/wiki/SysOps)
- [Development-Roadmap](https://github.com/DoSomething/message-broker/wiki/Development-Roadmap)
- [Producers](https://github.com/DoSomething/message-broker/wiki/Producers)
- [Consumers](https://github.com/DoSomething/message-broker/wiki/Consumers)
  - [MailChimp Details](https://github.com/DoSomething/message-broker/wiki/MailChimp) (service)
  - [Mandrill Details](https://github.com/DoSomething/message-broker/wiki/Mandrill-(service)) (service)
- [User API](https://github.com/DoSomething/mb-users-api)
- [Troubleshooting](https://github.com/DoSomething/message-broker/wiki/Troubleshooting)

Message Broker
==============
A system to manage communication / messages sent to DoSomething.org members.
The system is loosely coupled between producers:

- Drupal 7 websites, New and Old world: http://dosomething.org
- Other web applications

and consumers that issue email requests to vendors. Currently supporting:

- Mandrill: https://mandrillapp.com
- MailChimp: http://http://mailchimp.com

[RabbitMQ](http://www.rabbitmq.com)is used to manage the communication between the producer and
consumers. RabbitMQ acts as a communication bus that uses the [AMQP](http://amqp.org)
protocall. AMQP is an open, general-purpose protocol for
messaging.

- [Development Road Map - v0.3.x](https://github.com/DoSomething/message-broker/wiki/Development-Roadmap)
![0.3.0](https://raw.github.com/DoSomething/message-broker/master/resources/0.3.0-Pat-140302.jpg)

### Outline
The DoSomething Message Broker system consists of:
* **Message Broker Producers**
  * [Message Broker Producer](https://github.com/DoSomething/message_broker_producer) (Drupal Module)
    * Currently in use on both the old and new world DoSomething Drupal sites.
  * **MailChimp Unsubscribe Web Hooks Producer**  (0.3.0)
* **Message Broker Consumers**
  * Standalone scripts to consume entries in the RabbitMQ queues
    * **Consumer - Transactionals** (0.1.x)
      * Standalone script to consume entries in the "transactionalQueue" queue that sends requests to Mandrill to generate email messages. Runs as daemon process watch queue for entries.
    * **Consumer - Registrations** (0.2.x)
      * Standalone script to consume entries in the userRegistrationQueue and mailchimpCampaignSignupQueue queues. Both process entries for batch submission to MailChimp to create email entries and assign interest group (campaign) settings. Runs a daily Jenkins cron job.
    * **Consumer - Email Unsubscribes** (0.3.x)
* **Message Broker PHP Object Library** (shared by producers and consumers)
  * https://github.com/DoSomething/messagebroker-phplib
* [**config.inc**](https://sites.google.com/a/dosomething.org/tech/server/sensitive-config-variables/message-broker?pli=1) - environment variables (DoSomething password protected) shared by all producers, consumers and library.