#mbp-user-import

[Message Broker](https://github.com/DoSomething/message-broker/wiki) - [Producers](https://github.com/DoSomething/message-broker/wiki/Producers) - User import from CVS sources.

This producer triggers a series of consumers and producers detailed below. The
"triggering" is managed by Jenkins (http://10.241.0.14:8080) on the `rabbit1` server which typically runs every 3 hours in search of a csv file with the current date (xxxx-xx-xx.csv) in `mbp-user-import/data`.

#Importing users from niche.com

**Step 1**: Download CSV file from gmail (machines@dosomething.org) to local download direcory.
  - see Gleb for "K" password, download to local "downloads" directory. Example:
```
$ pwd
ex: /Users/darrenlee/Downloads
```
**Step 2**: Upload CSV file to admin server voa scp
```
$ scp -P 38383 20yy-mm-dd.csv dosomething@10.241.0.21:/home/dosomething/20yy-mm-dd.csv
```
**Step 3**: ssh to admin server
```
$ ssh dosomething@admin.dosomething.org -p 38383
```
**Step 4**: Transfer CSV file from admin to rabbit1 server via `rsync`: `rabbit1 -> /opt/rabbit/mbp-user-import` using the `machines` user.
```
$ rsync --chmod=u+rw,g+rw,o+r 20xx-xx-xx.csv machines@10.241.0.14:/opt/rabbit/mbp-user-import/data/20xx-xx-xx.csv
```
**Note**: `rsync` is used rather than `scp` as `rsync` supports setting the file permissions of the remote file.

**Note**: The Jenkins cron job looks for a csv file with today's date every 4 hours. When the file is process the file name is changed by appending the timestamp of the process time. This prevents the file from being processed again on the next Jenkins scheduled run of the script.

** In the case where a csv file from a previous date needs to be processed**:

**Alternative Step 4.1**: After uploading the csv file to `/opt/rabbit/mbp-user-import/data/20xx-xx-xx.csv`, from the command line:
```
$ php mbp-user-import.php 20xx-xx-xx.csv
```
This will import the csv file which can be confirmed by the presence of entries in the `userImportQueue` in the RabbitMQ Managment dashboard (http://10.241.0.14:15672/#/queues). 

**Alternative Step 4.2**:
The queue will need to be processed by trigging the `mbc-user-import` Jenkins job: http://10.241.0.14:8080.

**Step 5**: Upload CSV file to box.com account `https://dosomething.app.box.com/files`:
-> User Imports -> niche.com


## Notes:
- Wait for `mbp-user-import` to run via Jenkins every 3 hours, it will detect the presence of the upload csv file... or trigger in manually via the rabbit1 Jenkins dashboard: `http://10.241.0.14:8080`.

- `mbp-user-import` will only detect the presence of files from the same day that follow the format `Y-m-d.csv`.

- When `mbc-user-import` is done processing there will be entries in the userImportQueue (check status in RabbitMQ Management  dashboard: http://10.241.0.14:15672/#/queues). 

- There will also be an entry in the `import-summaries` collection in the `mb-logging` database on the apps server that logs the import file name and the number of user entries. This is the result of an entry in the `userImportExistingLoggingQueue` which is consumed by `mbc-import-logging` app resulting in a cURL call to `mb-logging-api` that makes an entry in the `mb-logging` database.
```
dosomething@QAapps:~$ mongo
MongoDB shell version: 2.4.9
connecting to: test

> show databases
drupal-logging	0.203125GB
ds-logging	(empty)
ds-users	(empty)
local	0.078125GB
mailchimp-users	(empty)
mb-campaigns	0.203125GB
mb-logging	0.203125GB
mb-users	3.9521484375GB
mb-users-test	0.203125GB
test	(empty)

> use mb-logging
switched to db mb-logging

> show collections
import-summaries
system.indexes
test
userimport-niches

> db['import-summaries'].find({target_CSV_file : "2014-10-04.csv"}).pretty()
{
	"target_CSV_file" : "2014-10-04.csv",
	"signup_count" : 1863,
	"skipped" : 0,
	"source" : "niche.com",
	"log_type" : "user_import",
	"_id" : ObjectId("5430a26f7f7511605e328dff"),
	"logged_date" : ISODate("2014-10-05T01:44:16Z"),
	"__v" : 0
}
```
- When `mbp-user-import` is done processing it will start the `mbc-user-import` Jenkins job. This job does the following:
  - Checks each `userImportQueue` entry to see if there's already a user entry in Mailchimp or Mobile Commons. If so, an entry is created in `userImportExistingLoggingQueue` resulting in a log entry in the `mb-logging -> userimport-niches` collection.
  - If a phone number is supplied by the niche.com submission that does not already exist, an entry in the `mobileCommonsQueue` that's consumed by `mbc-registration-mobile` is created resulting in a entry in Mobile Commons that's opted into the general optin path.
    - If the number results in a "underlivable" response from Mobile Commons it's logged indicating the number is not a mobile number.
  
  - If an email address is supplied by the niche.com submission:
    - A cURL request to the Drupal site to create a new user is made which results in:
        - Send a new user welcome email via the `transactionalQueue` (`mbc-transactional-email` - Mandrill transaction) that provides a temporary Drupal user account password.
        - Send a welcome email detailing the connection to niche.com
      - If the user exists
        - Log the existance of the user (existing email) via `userImportExistingLoggingQueue`
        - Only send the welcome email detailing the connection to niche.com
    - The user details are sent to Mailchimp.
      - If the email already exists a log entry is made in mb-logging
  - All of the user data is submitted to `userAPIRegistrationQueue` to create a user document in the `mb-user` database via `mbc-userAPI-registration` (`mb-user-api`).
  
- When `mbc-user-import` is done processing the `mbp-logging-reports` job is started resulting in an email report being generated detailing the daily results of the import including the existing users vs the new users. The report is sent to:
```
  - dlee@dosomething.org
  - mlidey@dosomething.org
  - mholford@dosomething.org
  - jbladt@dosomething.org
```

## Other items of interest:

- When `mbc-user-import` is running you should see:
  - All of the queue entries in `userImportQueue` moved to "Unacked" up to 5000 messages
  - The `transactionalQueue` will become backed up in the Acked state and if overloaded the Ready state. This is fine, it will processed until the queue is empty. The calls to Mandrill are slower than `mbc-transactional-email` processes the queue entries.
  - The `userRegistrationQueue` will become backed up as the Mailchimp call is processed in batches of 200 every 10 minutes. This queue will slowly return to zero.
    
- When `mbp-logging-reports` is done processing you can search for sent messages in Mandrill to any of the report emails once the `transactionalQueue` has returned to zero. The message will have a subject of "User Import Report - \<report date\>".