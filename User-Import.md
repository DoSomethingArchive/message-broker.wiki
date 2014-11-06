> [Wiki](https://github.com/DoSomething/message-broker/wiki) : [Systems](https://github.com/DoSomething/message-broker/wiki/Systems) : **User Import**

Users from various sources are imported into the Message Broker system via data found in CSV files. An imported user results in the creation of user records in:
- Drupal
- Mobile Commons (if phone number provided)
- Mailchimp (if email provided)
- `mb-users` a datastore of user information indexed by email 

### RabbitMQ System Diagram
- coming soon

### Manual Kick-Off Steps

- [How to add files received by email](https://github.com/DoSomething/message-broker/wiki/User-importing)