* **Consumer - Transactionals** (0.1.x): [mbc-transactional-email](https://github.com/DoSomething/mbc-transactional-email)
User activity triggered messages (campaign sign up / report back, general user registration, password reset request)
* **Consumer - User Campaign Activity to Mailchimp** (0.2.x): [mbc-registration-email](https://github.com/DoSomething/mbc-registration-email)
  User campaign signups trigger updates to Mailchimp to keep email address updated with interest group (staff pic) settings. The interest group settings are used in Mailchimp to segment lists for general campaign mail outs.
* **Consumer - Email Unsubscribe** (0.3.x): [mbc-user-unsubscribe](https://github.com/DoSomething/mbc-user-unsubscribe)
  User unsubscription on Mailchimp triggers a webhook that triggers the consumer to update the User API subscription setting.
* **Consumer - User API New Site Registrations** (0.4.x): [mbc-userAPI-registration](https://github.com/DoSomething/mbc-userAPI-registration)
  The User API is updated with new user account creation events.
* **Consumer - User API Campaign updates** (0.4.x): [mbc-userAPI-campaignActivity](https://github.com/DoSomething/mbc-userAPI-campaignActivity)
  The User API is updated with campaign signup and report activities.
* **Consumer - Mailchimp User (email) status** (0.4.x): [mbc-mailchimp-status](https://github.com/DoSomething/mbc-mailchimp-status)
  Updates to Mailchimp may return error messages such as invalid email or email banned. The User API is updated with the error code to prevent future mailings to the address.
* **Consumer - Mailchimp Resubscription** (0.4.x): [mbc-mailchimp-resubscribe](https://github.com/DoSomething/mbc-mailchimp-resubscribe)
  When Mailchimp reports that an email has unsubscribed, a new campaign signup triggers a re subscription to Mailchimp.
* **Consumer - User Events** (0.4.x): [mbc-user-events](https://github.com/DoSomething/mbc-user-event)
  Passive user event triggered messages - birthday, registration anniversary
* **Consumer - Campaign API** (0.5.x): [mbc-campaign-cache](https://github.com/DoSomething/mbc-campaign-cache)
  Sends campaign settings to Campaign API (MongoDB). Used by mbc-digest-email to compose user digest messages.
  
**In Development**
* **Consumer - Digest** (0.5.x): [mbc-digest-email](https://github.com/DoSomething/mbc-digest-email)
  Daily batch digest email message consisting of campaign details the user (email) is currently signed up for but had not reported back.
* **Consumer - Cache** (0.6.x): mbc-cache
  Store persistent values in caching system (MongoDB). 
