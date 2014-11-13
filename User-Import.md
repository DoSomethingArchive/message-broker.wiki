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
- [mbc-user-digest](https://github.com/DoSomething/mbc-user-import)
  - Consumes `userImportQueue`
  - Checks for Drupal user, creates new one if it doesn't exist
    - Send transactional email informing (via mbc-transactional-email) the user of a temporary password of the new account
  - Send transactional email (via mbc-transactional-email) welcoming the user from the source of the CSV file explaining how their contact information was imported into the DoSomething system.
  - Signup to Mobile Commons (mobile), check to see if the number already exists. Add number or log existing.
  - Add email to Mailchimp for future segmentation

- [mbc-logging-reports](https://github.com/DoSomething/mbp-logging-reports)
  - Generate reports based on logged data
    - Number of user imported by batch
    - Number of existing users by import batch

### RabbitMQ System Diagram
- coming soon

### Guides

- [How to manually setup import files](https://github.com/DoSomething/message-broker/wiki/User-importing)