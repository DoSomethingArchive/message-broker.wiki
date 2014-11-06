> [Developer Getting Started](https://github.com/DoSomething/message-broker/wiki/Development-How-To) : Development Tools and Setup

All producers and consumers can be written in an language provided they can connect to RabbitMQ. Often PHP is used in conjunction with the messagebroker-phplib library but node.js and Python are also used. As long as there's a AMPQ library it should be possible - *"pick your poison!"*.

PHP Tools
----
- Composer: https://getcomposer.org/doc/00-intro.md#installation-nix which will be use to manage dependencies by downloading libraries defined in the "require": section of a `composer.json` file. Composer is used to create autoload functionality for use by the application.

Setup
----
- `composer.json` file containing configuration settings (including required libraries) for the application. Required libraries typically include:
```
"require": {
  "php": ">= 5.3.0",
  "videlalvaro/php-amqplib": "v2.1.0",
  "DoSomething/messagebroker-phplib": "0.1.*",
  ...
```
- A symlink in the root of the application to mb-config.inc in the [messagebroker-config](https://github.com/DoSomething/messagebroker-config) repository.
- A symlink in the root of the application to wherever the mb-secure-config.inc file is. The contents of the file contain sensitive access details. Look in the DoSomething Tech wiki for details. 
- Further configurations can be found at the [Config wiki page](https://github.com/DoSomething/message-broker/wiki/Config).

NodeJS Tools
----
- coming soon

Applications
----
[RabbitMQ](http://www.rabbitmq.com/download.html) - A local copy of RabbitMQ can be used to be able to have full access to certain exchange/queues. There's also a development vhost "sandbox" that can be used for development that requires connecting to the remote server.

