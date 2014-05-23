All producers and consumers can be written in an language provided they can connect to RabbitMQ. In the case of DoSomething, PHP is used.

Tools
----
- Install Composer: https://getcomposer.org/doc/00-intro.md#installation-nix which will be use to manage dependencies.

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
- A symlink in the root of the application to wherever the mb-secure-config.inc file is. The contents of the file contain sensative access details. Look in the DoSomething Tech wiki for details. 
- Further configurations can be found at [Config wiki page](https://github.com/DoSomething/message-broker/wiki/Config).
