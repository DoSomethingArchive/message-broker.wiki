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
- Producers and consumers will be responsible for including the file to get the necessary environment vars from it.
```
  require('mb-secure-config.inc');
  require('mb-config.inc');
```

