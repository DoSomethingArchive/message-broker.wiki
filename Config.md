### mb-config.inc
A single config file (mb-config.inc) is maintained in its own private repo (git@github.com:DoSomething/messagebroker-config.git). 

- The file will be deployed to /opt/rabbit. 
- All producers and consumer apps will have a symlink to this file in their root directories. Typically this will be /opt/rabbit/producer and /opt/rabbit/consumer
- Producers and consumers will be responsible for including the file to get the necessary vars from it.

### Rabbit Server
- vhost: dosomething
- user: dosomething

Admin Dashboard: http://10.241.0.14:15672 via a VPN connection.

### Application config/constants
See https://sites.google.com/a/dosomething.org/tech/server/sensitive-config-variables/message-broker for details. Requires DoSomething access.

- Host: 10.241.0.14
- Username: dosomething
- Port: 5672
- vHost: dosomething

**Applications**

"application_id"
- Drupal (Old World): 1
- Drupal (New World): 2
- mbp-mailchimp-webhooks: 3
- mbp-campaign-digest: 4