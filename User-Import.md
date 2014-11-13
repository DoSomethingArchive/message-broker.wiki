> [Wiki](https://github.com/DoSomething/message-broker/wiki) : [Systems](https://github.com/DoSomething/message-broker/wiki/Systems) : **User Import**
***

Users from various sources are imported into the Message Broker system via data supplied in CSV files. An imported user results in the creation of user records in:
- Drupal
- Mobile Commons (if phone number provided)
- Mailchimp (if email provided)
- `mb-users` a datastore of user information indexed by email 

### Producers
- [mbp-user-import](https://github.com/DoSomething/mbp-user-import)
  - Loads data from CSV file
  - Creates entries in `userImportQueue` bases in data in CSV file
  - Logs details about the CSV file to ( [mb-logging-api](https://github.com/DoSomething/mb-logging-api) )

### Consumers
- [mbp-user-digest](https://github.com/DoSomething/mbp-user-digest)
  - Queries the `mb-user` database to collect users who have active campaign signups.
  - Generates entries in the `userDigestQueue` with a payload the details a users campaign activity.

### RabbitMQ System Diagram
- coming soon

### Guides

- [How to manually setup import files](https://github.com/DoSomething/message-broker/wiki/User-importing)