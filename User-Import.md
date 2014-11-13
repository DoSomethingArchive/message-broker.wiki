> [Wiki](https://github.com/DoSomething/message-broker/wiki) : [Systems](https://github.com/DoSomething/message-broker/wiki/Systems) : **User Import**
***

Users from various sources are imported into the Message Broker system via data supplied in CSV files. An imported user results in the creation of user records in:
- Drupal
- Mobile Commons (if phone number provided)
- Mailchimp (if email provided)
- `mb-users` a datastore of user information indexed by email 

### Producers

### Consumers

### RabbitMQ System Diagram
- coming soon

### Guides

- [How to manually setup import files](https://github.com/DoSomething/message-broker/wiki/User-importing)