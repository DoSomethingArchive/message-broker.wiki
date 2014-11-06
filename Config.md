> [Wiki](https://github.com/DoSomething/message-broker/wiki) : **Config**
***

### mb-config.inc/json
A single config file (mb-config.inc - PHP / mb-config.json - JS) is maintained in its own [private repo](https://github.com/DoSomething/messagebroker-config). 

- The file is deployed to /opt/rabbit/messagebroker-config/mb-config.inc on `rabbit1` and `rabbit2`. 
- The mb-secure-config.inc file should also be in this location but **not* in the repo. The .gitignore file will keep this file out of the repo.
- All producers and consumer apps will have a symlink to this file in their root directories. Example symlink setup from the command line:
```
$ ln -s /opt/rabbit/messagebroker-config/mb-config.inc /opt/rabbit/mbc-registration-email/mb-config.inc
```
- Producers and consumers will be responsible for including the file to get the necessary vars from it.
```
  require('mb-secure-config.inc');
  require('mb-config.inc');
```

## Rabbit Server
- vhost: dosomething
- user: dosomething

**Admin Dashboard**: http://10.241.0.14:15672 via a VPN connection.

### Daemonizing: Ubuntu

A simple [Upstart-style script](https://gist.github.com/mshmsh5000/aaabf09c6304bf642b8f) should be sufficient on modern Ubuntu distros. The files lives on `rabbit1` at: `/etc/init/mbc-transactional-email.conf`

## Application config/constants
### mb-secure-config.inc
See https://sites.google.com/a/dosomething.org/tech/server/sensitive-config-variables/message-broker for details. Requires DoSomething access.

- Host: 10.241.0.14
- Username: dosomething
- Port: 5672
- vHost: dosomething

Development
- Host: 10.241.0.14
- Username: sandbox
- Port: 5672
- vHost: sandbox

**Applications**

"application_id"
- Drupal (Old World): 1
- Drupal (New World): 2
- mbp-mailchimp-webhooks: 3
- mbp-campaign-digest: 4