```
$payload = array(
  'activity' => 'unsubscribe-user',
  'email' => 'test@dosomething.org',
  'merge_vars' => array(
    'FNAME' => 'First-Name',
    'UID' => 1234
  ),
);
message_broker_producer_request('produceEmailUnsubscribe', $payload);
```

* Create exchange to direct entries in EmailUnsubscribe queue as well as a transactional email to confirm unsubscription.