Supports the following transactional types:

**New User Registration (not login)**
```
$payload = array(
  'activity' => 'user-register',
  'email' => 'test@dosomething.org',
  'merge_vars' => array(
    'FNAME' => 'First-Name',
    'UID' => 1234
  ),
);
message_broker_producer_request('produceTransactional', $payload);
```

**Password Reset requests**
```
$payload = array(
  'activity' => 'password-reset',
  'email' => 'test@dosomething.org',
  'merge_vars' => array(
    'FNAME' => 'First-Name',
    'UID' => 1234,
    'RESET-LINK' => 'reset/1234qwerty5678
  ),
);
message_broker_producer_request('produceTransactional', $payload);
```
Mandrill Template: https://mandrillapp.com/templates/preview?id=password-reset-email

**Campaign Signups**
It's ok if this results in a new user registration as well producing two transactional email messages.
```
$payload = array(
  'activity' => 'campaign-signup',
  'email' => 'test@dosomething.org',
  'merge_vars' => array(
    'FNAME' => 'First-Name',
    'UID' => 1234,
    'CAMPAIGN-ID' => 1234
    'CAMPAIGN-TITLE' => 'Campaign Test Title',
    'ACTION' => 'Some call to action',
    'STEP-ONE' => 'Step one from Do It',
    'STEP-TWO' => 'Step two from Do It',
    'STEP-THREE' => 'Step three from Do It',
  ),
);
message_broker_producer_request('produceTransactional', $payload);
```

**Campaign Report backs**
```
$payload = array(
  'activity' => 'campaign-reportback',
  'email' => 'test@dosomething.org',
  'merge_vars' => array(
    'FNAME' => 'First-Name',
    'UID' => 1234,
    'CAMPAIGN-ID' => 1234
  ),
);
message_broker_producer_request('produceTransactional', $payload);
```