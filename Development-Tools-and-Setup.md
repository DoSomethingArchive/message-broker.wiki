All producers and consumers can be written in an language provided they can connect to RabbitMQ. In the case of DoSomething, PHP is used.

Prerequisites
----
- Install Composer: https://getcomposer.org/doc/00-intro.md#installation-nix which will be use to manage dependances.
- `composer.json` file containing configuration settings (including required libraries) for the application. Required libraries typically include:
```
"require": {
  "php": ">= 5.3.0",
  "videlalvaro/php-amqplib": "v2.1.0",
  "DoSomething/messagebroker-phplib": "0.1.*",
  ...
```
        


Clone the messagebroker-config repository: https://github.com/DoSomething/messagebroker-config.
Create a symlink in the root of mbp-mailchimp-webhooks to mb-config.inc in messagebroker-config.
Create a symlink in the root of mbp-mailchimp-webhooks to wherever the mb-secure-config.inc file is.
Publish Messages with the Producer

Install dependencies: composer install
Send POST requests to mbp-mailchimp-webhooks.php.
Notes

To simulate unsubscribe webhook events, make sure to include a type parameter set to unsubscribe.
As a basic layer of security against spam, a proper key needs to be included in the URL. See code to find out what it should be.