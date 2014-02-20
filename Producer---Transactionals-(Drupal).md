Supports the following transactional types:
* New User Registration (not login)
* Password Reset requests
* Campaign Signups (it's ok if this results in a new user registration as well producing two transactional email messages / message_broker_producer_request()s
* Campaign Report backs