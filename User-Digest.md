> [Wiki](https://github.com/DoSomething/message-broker/wiki) : [Systems](https://github.com/DoSomething/message-broker/wiki/Systems) : **User Digest**
***

The "**User Digest**" system within the Message Broker system provides a "digest" / summary listing sent as an email message of all of the active campaigns a user is signed up for and has not yet reported back to. The goal:
- regularly inform the user of the campaigns they're involved in in a summary format
- reduce the number of messages sent to a user
- provide a way to "push" campaign information to the user

### Producers
- [mbp-user-digest](https://github.com/DoSomething/mbp-user-digest)
  - Queries the `mb-user` database to collect users who have active campaign signups.
  - Generates entries in the `userDigestQueue` with a payload the details a users campaign activity.

### Consumers
- [mbc-digest-email](https://github.com/DoSomething/mbc-digest-email)
  - Consumes the `userDigestQueue`.
  - Filter by:
    - Include only campaigns the user has not reported back to
    - Discard closed campaign entries
    - Staff Pick at top of listing
    - Limit the number of campaigns in list

### RabbitMQ System Diagram
- coming soon