```
$payload = array(
  'activity' => 'unsubscriber-user',
  'email' => 'test@dosomething.org',
  'merge_vars' => array(
    'FNAME' => 'First-Name',
    'UID' => 1234
  ),
);
message_broker_producer_request('produceEmailUnsubscribe', $payload);
```