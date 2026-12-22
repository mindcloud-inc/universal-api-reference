# <img src="https://images.mindcloud.co/apps/icons/routee_1775498966229.png" alt="Routee logo" width="28" height="28"> Routee: Universal API

Routee is a communication platform for SMS, verification, failover, contact, lookup, validation, URL, and account workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/routee/latest
- **Category:** Support / Contact Center
- **Actions:** 188
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://routee.net
- **Vendor API docs:** https://docs.routee.net/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Check Account Balance](actions/check-account-balance.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/routee/actions/check-account-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (188)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get pricing for all Routee Services](actions/get-pricing-for-all-routee-services.md) | read | Retrieves pricing for all Routee services. |
| [Get your account transactions](actions/get-your-account-transactions.md) | read | Retrieves your current Routee account transactions. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Add Contacts to a specified group](actions/add-contacts-to-a-specified-group.md) | create | Adds contacts to a specified group in Routee. |
| [Add contacts to blacklist](actions/add-contacts-to-blacklist.md) | create | Adds contacts to the blacklist in Routee. |
| [Create a new contact](actions/create-a-new-contact.md) | create | Creates a new contact in Routee. |
| [Create a new group](actions/create-a-new-group.md) | create | Creates a new group in Routee. |
| [Create group from difference](actions/create-group-from-difference.md) | create | Creates group from difference in Routee. |
| [Create Labels](actions/create-labels.md) | create | Creates new contact labels in Routee. |
| [Delete a contact](actions/delete-a-contact.md) | delete | Deletes an existing contact from Routee. |
| [Delete Groups](actions/delete-groups.md) | delete | Deletes existing groups from your Routee account. |
| [Delete multiple contacts](actions/delete-multiple-contacts.md) | delete | Deletes multiple contacts from your Routee account. |
| [Get blacklisted contacts for service](actions/get-blacklisted-contacts-for-service.md) | read | Retrieves blacklisted contacts for service from Routee. |
| [Merge multiple groups](actions/merge-multiple-groups.md) | update | Merges multiple groups in your Routee account. |
| [Remove a group of contacts from the blacklist](actions/remove-a-group-of-contacts-from-the-blacklist.md) | delete | Removes a group of contacts from the blacklist in Routee. |
| [Remove Contacts from blacklist](actions/remove-contacts-from-blacklist.md) | delete | Removes contacts from the blacklist in Routee. |
| [Remove Contacts of a specified group](actions/remove-contacts-of-a-specified-group.md) | delete | Removes contacts of a specified group in Routee. |
| [Retrieve all the contacts](actions/retrieve-all-the-contacts.md) | read | Retrieves all the contacts from Routee. |
| [Retrieve details about a contact](actions/retrieve-details-about-a-contact.md) | read | Retrieves details about a contact from Routee. |
| [Retrieve one of the account's groups](actions/retrieve-one-of-the-accounts-groups.md) | read | Retrieves one of the account's groups from Routee. |
| [Retrieve the account's contact labels](actions/retrieve-the-accounts-contact-labels.md) | read | Retrieves the account's contact labels from Routee. |
| [Retrieve the account's groups](actions/retrieve-the-accounts-groups.md) | read | Retrieves the account's groups from Routee. |
| [Retrieve the account's groups in paged format](actions/retrieve-the-accounts-groups-in-paged-format.md) | read | Retrieves the account's groups in paged format from Routee. |
| [Update a contact's details](actions/update-a-contacts-details.md) | update | Updates a contact's details in Routee. |
| [View the Contacts of a specified group](actions/view-the-contacts-of-a-specified-group.md) | read | Retrieves the contacts of a specified group from Routee. |

### Email Api V1 / Addresses

| Action | Operation | Description |
| --- | --- | --- |
| [Change Variable for an Email Contact](actions/change-variable-for-an-email-contact.md) | create | Changes a variable for an email contact in Routee. |
| [Erase an email address from all mailing lists](actions/erase-an-email-address-from-all-mailing-lists.md) | delete | Deletes an email address from all mailing lists in Routee. |
| [Retrieve detail information about a specific email address](actions/retrieve-detail-information-about-a-specific-email-address.md) | read | Retrieves detail information about a specific email address from Routee. |
| [Retrieve general information about bulk of email address](actions/retrieve-general-information-about-bulk-of-email-address.md) | read | Retrieves general information about bulk of email address from Routee. |
| [Retrieve general information for a specific email address](actions/retrieve-general-information-for-a-specific-email-address.md) | read | Retrieves general information for a specific email address from Routee. |
| [Retrieve statistics for an email address by campaigns](actions/retrieve-statistics-for-an-email-address-by-campaigns.md) | read | Retrieves statistics for an email address by campaigns from Routee. |
| [Retrieve statistics for email addresses by campaigns and presence in lists](actions/retrieve-statistics-for-email-addresses-by-campaigns-and-presence-in-lists.md) | create | Retrieves statistics for email addresses by campaigns and presence in lists from Routee. |

### Email Api V1 / Blacklist / Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Blacklisting an email address](actions/blacklisting-an-email-address.md) | create | Adds an email address to the Routee blacklist. |
| [Check the user’s balance](actions/check-the-users-balance.md) | read | Retrieves the current user balance from Routee. |
| [Detailed balance info](actions/detailed-balance-info.md) | read | Retrieves detailed balance information from Routee. |
| [Erase an email address from the blacklist](actions/erase-an-email-address-from-the-blacklist.md) | delete | Deletes an email address from the blacklist in Routee. |
| [Unsubscribe contact from the defined mailing list](actions/unsubscribe-contact-from-the-defined-mailing-list.md) | read | Unsubscribes a contact from a Routee mailing list. |
| [View the blacklist](actions/view-the-blacklist.md) | read | Retrieves the current blacklist from Routee. |

### Email Api V1 / Campaigns/templates

| Action | Operation | Description |
| --- | --- | --- |
| [Campaign information](actions/campaign-information.md) | read | Retrieves detailed campaign information from Routee. |
| [Cancel a campaign](actions/cancel-a-campaign.md) | delete | Cancels an existing campaign in Routee. |
| [Country statistics](actions/country-statistics.md) | read | Retrieves detailed country statistics from Routee. |
| [Create a campaign](actions/create-a-campaign.md) | create | Creates a new campaign in Routee. |
| [Edit planned campaign](actions/edit-planned-campaign.md) | update | Updates an existing planned campaign in Routee. |
| [Edit template](actions/edit-template.md) | update | Updates an existing template in Routee. |
| [Get info about template](actions/get-info-about-template.md) | read | Retrieves info about template from Routee. |
| [Referrals statistics](actions/referrals-statistics.md) | read | Retrieves detailed referrals statistics from Routee. |
| [Retrieve a list of all templates in the account](actions/retrieve-a-list-of-all-templates-in-the-account.md) | read | Retrieves a list of all templates in the account from Routee. |
| [Retrieve a list of campaigns created by this book](actions/retrieve-a-list-of-campaigns-created-by-this-book.md) | read | Retrieves a list of campaigns created by this book from Routee. |
| [Retrieve information for a specific email address from a specific campaign](actions/retrieve-information-for-a-specific-email-address-from-a-specific-campaign.md) | read | Retrieves information for a specific email address from a specific campaign in Routee. |
| [Retrieve the list of campaigns](actions/retrieve-the-list-of-campaigns.md) | read | Retrieves the list of campaigns from Routee. |
| [Template creation](actions/template-creation.md) | create | Creates a new template in Routee. |

### Email Api V1 / Mailing Lists

| Action | Operation | Description |
| --- | --- | --- |
| [Add emails to a mailing list](actions/add-emails-to-a-mailing-list.md) | create | Adds emails to a mailing list in Routee. |
| [Calculate the cost of a campaign carried out by a mailing list](actions/calculate-the-cost-of-a-campaign-carried-out-by-a-mailing-list.md) | read | Calculates the cost of a campaign carried out by a mailing list in Routee. |
| [Create a mailing list](actions/create-a-mailing-list.md) | create | Creates a mailing list in Routee. |
| [Delete emails from a mailing list](actions/delete-emails-from-a-mailing-list.md) | delete | Deletes emails from a mailing list in Routee. |
| [Edit a mailing list](actions/edit-a-mailing-list.md) | update | Updates a mailing list in Routee. |
| [Erase a mailing list](actions/erase-a-mailing-list.md) | delete | Deletes a mailing list from Routee. |
| [Find all contacts in mailing list by value of variable](actions/find-all-contacts-in-mailing-list-by-value-of-variable.md) | read | Finds all contacts in mailing list by value of variable in Routee. |
| [Get a list of variables for a mailing list](actions/get-a-list-of-variables-for-a-mailing-list.md) | read | Retrieves a list of variables for a mailing list from Routee. |
| [Get total number of contacts in mailing list](actions/get-total-number-of-contacts-in-mailing-list.md) | read | Retrieves total number of contacts in mailing list from Routee. |
| [Retrieve a list of emails from a mailing list](actions/retrieve-a-list-of-emails-from-a-mailing-list.md) | read | Retrieves a list of emails from a mailing list in Routee. |
| [Retrieve a list of mailing lists](actions/retrieve-a-list-of-mailing-lists.md) | read | Retrieves a list of mailing lists from Routee. |
| [Retrieve information for specific email address from a mailing list](actions/retrieve-information-for-specific-email-address-from-a-mailing-list.md) | read | Retrieves information for specific email address from a mailing list in Routee. |
| [Retrieve mailing list information](actions/retrieve-mailing-list-information.md) | read | Retrieves mailing list information from Routee. |

### Email Api V1 / Senders

| Action | Operation | Description |
| --- | --- | --- |
| [Activate a sender](actions/activate-a-sender.md) | create | Activates an existing sender in Routee. |
| [Add a sender](actions/add-a-sender.md) | create | Adds a new sender in Routee. |
| [Delete a sender](actions/delete-a-sender.md) | delete | Deletes an existing sender from Routee. |
| [Receive the activation code at the sender’s email address](actions/receive-the-activation-code-at-the-senders-email-address.md) | read | Sends an activation code to the sender email in Routee. |
| [Retrieve a list of all of the senders](actions/retrieve-a-list-of-all-of-the-senders.md) | read | Retrieves a list of all of the senders from Routee. |

### Email Api V1 / Smtp

| Action | Operation | Description |
| --- | --- | --- |
| [Add a domain](actions/add-a-domain.md) | create | Adds a new domain in Routee. |
| [Erase from the unsubscribed list](actions/erase-from-the-unsubscribed-list.md) | delete | Deletes entries from the unsubscribed list in Routee. |
| [Get total amount of bounces](actions/get-total-amount-of-bounces.md) | read | Retrieves total amount of bounces from Routee. |
| [New domain verification](actions/new-domain-verification.md) | read | Creates a new domain verification in Routee. |
| [Retrieve a list of allowed domains](actions/retrieve-a-list-of-allowed-domains.md) | read | Retrieves a list of allowed domains from Routee. |
| [Retrieve a list of emails](actions/retrieve-a-list-of-emails.md) | read | Retrieves a list of emails from Routee. |
| [Retrieve bounces per 24 hours](actions/retrieve-bounces-per24-hours.md) | read | Retrieves bounces per 24 hours from Routee. |
| [Retrieve information for a specific email](actions/retrieve-information-for-a-specific-email.md) | read | Retrieves information for a specific email from Routee. |
| [Retrieve information for list of emails](actions/retrieve-information-for-list-of-emails.md) | create | Retrieves information for list of emails from Routee. |
| [Retrieve the list of unsubscribed](actions/retrieve-the-list-of-unsubscribed.md) | read | Retrieves the list of unsubscribed from Routee. |
| [Retrieve the sender’s IP address](actions/retrieve-the-senders-ip-address.md) | read | Retrieves the sender's IP address from Routee. |
| [Retrieve total amount of sent emails](actions/retrieve-total-amount-of-sent-emails.md) | read | Retrieves total amount of sent emails from Routee. |
| [Send an email](actions/send-an-email.md) | create | Sends an email message with Routee. |
| [Unsubscribing a recipient](actions/unsubscribing-a-recipient.md) | create | Unsubscribes a recipient from Routee email delivery. |

### Email Api V2

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve a list of domains](actions/retrieve-a-list-of-domains.md) | read | Retrieves a list of domains from Routee. |
| [Send Transactional Email](actions/send-transactional-email.md) | create | Sends transactional email messages with Routee. |
| [Send Transactional Email via SendGrid Compatibility Layer](actions/send-transactional-email-via-sendgrid-compatibility-layer.md) | create | Sends transactional email through Routee's SendGrid compatibility layer. |

### Email Validator

| Action | Operation | Description |
| --- | --- | --- |
| [Perform an Email Validator request](actions/perform-an-email-validator-request.md) | create | Creates an email validator request in Routee. |
| [Track an Email Validator request](actions/track-an-email-validator-request.md) | read | Tracks an email validator request in Routee. |
| [Track multiple Email Validator requests with filters based on specific time range](actions/track-multiple-email-validator-requests-with-filters-based-on-specific-time-range.md) | read | Tracks multiple email validator requests with filters based on specific time range in Routee. |

### Failover

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Failover trackings](actions/retrieve-failover-trackings.md) | read | Retrieves failover tracking records from Routee. |
| [Search failover trackings](actions/search-failover-trackings.md) | read | Searches Routee for failover tracking records. |
| [Send a Failover Message](actions/send-a-failover-message.md) | create | Sends a failover message with Routee. |

### Ip Whitelisting

| Action | Operation | Description |
| --- | --- | --- |
| [Delete all IP whitelisting settings for API](actions/delete-all-ip-whitelisting-settings-for-api.md) | delete | Deletes all API IP whitelisting settings from Routee. |
| [Get whitelisted IP's for an application](actions/get-whitelisted-ips-for-an-application.md) | read | Retrieves whitelisted IPs for an application from Routee. |
| [IP whitelisting set up](actions/ip-whitelisting-set-up.md) | update | Sets up API IP whitelisting in Routee. |
| [Update the IP whitelisting of API](actions/update-the-ip-whitelisting-of-api.md) | update | Updates API IP whitelisting in Routee. |

### Number Lookup

| Action | Operation | Description |
| --- | --- | --- |
| [Perform a Lookup enquiry for a mobile number](actions/perform-a-lookup-enquiry-for-a-mobile-number.md) | create | Creates a number lookup request in Routee. |
| [Track a Number Lookup request](actions/track-a-number-lookup-request.md) | read | Tracks a number lookup request in Routee. |
| [Track multiple Number Lookup requests with filters](actions/track-multiple-number-lookup-requests-with-filters.md) | read | Tracks multiple number lookup requests with filters in Routee. |

### Number Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Validate a phone number](actions/validate-a-phone-number.md) | read | Validates a phone number in Routee. |

### Numbers

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel a Number](actions/cancel-a-number.md) | delete | Cancels an existing number in Routee. |
| [Rent a Number](actions/rent-a-number.md) | create | Rents a new number in Routee. |
| [Update a Number](actions/update-a-number.md) | update | Updates an existing number in Routee. |
| [View all the available numbers](actions/view-all-the-available-numbers.md) | read | Retrieves all the available numbers from Routee. |
| [View all the available numbers with filters](actions/view-all-the-available-numbers-with-filters.md) | read | Retrieves all the available numbers with filters from Routee. |
| [View all your numbers](actions/view-all-your-numbers.md) | read | Retrieves all your numbers from Routee. |

### Pools Api

| Action | Operation | Description |
| --- | --- | --- |
| [Add a Number to a pool](actions/add-a-number-to-a-pool.md) | update | Adds a number to a pool in Routee. |
| [Create a Pool](actions/create-a-pool.md) | create | Creates a new pool in Routee. |
| [Delete a number from a pool](actions/delete-a-number-from-a-pool.md) | delete | Removes a number from a pool in Routee. |
| [Delete a Pool](actions/delete-a-pool.md) | delete | Deletes an existing pool from Routee. |
| [Edit a Pool](actions/edit-a-pool.md) | update | Updates an existing pool in Routee. |
| [Retrieve all the Pools of an account](actions/retrieve-all-the-pools-of-an-account.md) | read | Retrieves all the pools of an account from Routee. |
| [Retrieve info for a specific Pool](actions/retrieve-info-for-a-specific-pool.md) | read | Retrieves info for a specific pool from Routee. |
| [Retrieve the Numbers that belongs to a specific Pool](actions/retrieve-the-numbers-that-belongs-to-a-specific-pool.md) | read | Retrieves the numbers that belongs to a specific pool from Routee. |
| [Send SMS using a Pool](actions/send-sms-using-a-pool.md) | create | Sends SMS using a pool with Routee. |

### Push Notifications

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve the details of a Push Notification](actions/retrieve-the-details-of-a-push-notification.md) | read | Retrieves the details of a push notification from Routee. |
| [Send a Single Push Notification](actions/send-a-single-push-notification.md) | create | Sends a single push notification with Routee. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Check Account Balance](actions/check-account-balance.md) | read | Retrieves your current Routee account balance. |

### Statistic Reports

| Action | Operation | Description |
| --- | --- | --- |
| [View Time Summary Analytics for a bulk send out - campaign](actions/view-time-summary-analytics-for-a-bulk-send-out-campaign.md) | read | Retrieves time summary analytics for a bulk send out - campaign from Routee. |
| [View Time Summary Analytics for a country](actions/view-time-summary-analytics-for-a-country.md) | read | Retrieves time summary analytics for a country from Routee. |
| [View Time Summary Analytics for a country and a network](actions/view-time-summary-analytics-for-a-country-and-a-network.md) | read | Retrieves time summary analytics for a country and a network from Routee. |
| [View Time Summary Analytics for a range of Messages](actions/view-time-summary-analytics-for-a-range-of-messages.md) | read | Retrieves time summary analytics for a range of messages from Routee. |
| [View Volume and Price Analytics for a range of Lookup Records](actions/view-volume-and-price-analytics-for-a-range-of-lookup-records.md) | read | Retrieves volume and price analytics for a range of lookup records from Routee. |
| [View Volume and Price Analytics for a range of Messages](actions/view-volume-and-price-analytics-for-a-range-of-messages.md) | read | Retrieves volume and price analytics for a range of messages from Routee. |
| [View Volume and Price Analytics for a range of Number Validator Records](actions/view-volume-and-price-analytics-for-a-range-of-number-validator-records.md) | read | Retrieves volume and price analytics for a range of number validator records from Routee. |
| [View Volume and Price Analytics for a specific bulk send out - campaign](actions/view-volume-and-price-analytics-for-a-specific-bulk-send-out-campaign.md) | read | Retrieves volume and price analytics for a specific bulk send out - campaign from Routee. |
| [View Volume and Price Analytics for a specific country](actions/view-volume-and-price-analytics-for-a-specific-country.md) | read | Retrieves volume and price analytics for a specific country from Routee. |
| [View Volume and Price Analytics for a specific country and Network](actions/view-volume-and-price-analytics-for-a-specific-country-and-network.md) | read | Retrieves volume and price analytics for a specific country and network from Routee. |

### Telegram Api

| Action | Operation | Description |
| --- | --- | --- |
| [Check Send Ability](actions/check-send-ability.md) | read | Retrieves your Routee send ability status. |
| [Check Verification Status](actions/check-verification-status.md) | read | Retrieves the verification status from Routee. |
| [Revoke Verification Message](actions/revoke-verification-message.md) | delete | Revokes a verification message in Routee. |
| [Send Verification Message](actions/send-verification-message.md) | create | Sends a verification message with Routee. |

### Text Messaging

| Action | Operation | Description |
| --- | --- | --- |
| [Analyse an SMS message](actions/analyse-an-sms-message.md) | read | Analyzes an SMS message in Routee. |
| [Analyze Bulk Messages - Campaigns](actions/analyze-bulk-messages-campaigns.md) | read | Analyzes bulk message campaigns in Routee. |
| [Delete a scheduled bulk send out - campaign](actions/delete-a-scheduled-bulk-send-out-campaign.md) | delete | Deletes a scheduled bulk send out - campaign from Routee. |
| [Retrieve details for a bulk send out - campaign](actions/retrieve-details-for-a-bulk-send-out-campaign.md) | read | Retrieves details for a bulk send out - campaign from Routee. |
| [Retrieve the countries that are supported by Quiet Hours feature](actions/retrieve-the-countries-that-are-supported-by-quiet-hours-feature.md) | read | Retrieves the countries that are supported by quiet hours feature from Routee. |
| [Send an SMS](actions/send-an-sms.md) | create | Sends an SMS message with Routee. |
| [Send Bulk Messages - Campaigns](actions/send-bulk-messages-campaigns.md) | create | Sends bulk messages - campaigns with Routee. |
| [Track an SMS](actions/track-an-sms.md) | read | Tracks an SMS message in Routee. |
| [Track multiple messages for a specific bulk send out - campaign](actions/track-multiple-messages-for-a-specific-bulk-send-out-campaign.md) | read | Tracks multiple messages for a specific bulk send out - campaign in Routee. |
| [Track multiple messages with filters for a specific time range](actions/track-multiple-messages-with-filters-for-a-specific-time-range.md) | read | Tracks multiple messages with filters for a specific time range in Routee. |
| [Update a scheduled bulk send out - campaign](actions/update-a-scheduled-bulk-send-out-campaign.md) | update | Updates a scheduled bulk send out - campaign in Routee. |

### Two Factor Authentication

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel a pending verification](actions/cancel-a-pending-verification.md) | delete | Cancels a pending verification in Routee. |
| [Confirm a verification by its ID](actions/confirm-a-verification-by-its-id.md) | update | Confirms a verification by its ID in Routee. |
| [Get Statistic Reports for all your account verifications](actions/get-statistic-reports-for-all-your-account-verifications.md) | read | Retrieves statistic reports for all your account verifications from Routee. |
| [Perform a verification](actions/perform-a-verification.md) | create | Creates a new verification in Routee. |
| [Retrieve a verification status](actions/retrieve-a-verification-status.md) | read | Retrieves a verification status from Routee. |
| [Retrieve Verification Statistics for any of your account applications](actions/retrieve-verification-statistics-for-any-of-your-account-applications.md) | read | Retrieves verification statistics for any of your account applications from Routee. |

### Url Services

| Action | Operation | Description |
| --- | --- | --- |
| [Perform a URL analysis](actions/perform-a-url-analysis.md) | create | Analyzes a URL request in Routee. |

### Url Shortener

| Action | Operation | Description |
| --- | --- | --- |
| [Get a list of available domains](actions/get-a-list-of-available-domains.md) | read | Retrieves a list of available domains from Routee. |
| [Get paged analytics](actions/get-paged-analytics.md) | read | Retrieves paged analytics data from Routee. |
| [Get shorten URL info for monitoring purposes](actions/get-shorten-url-info-for-monitoring-purposes.md) | read | Retrieves shortened URL monitoring details from Routee. |
| [URL shortener](actions/url-shortener.md) | create | Creates a shortened URL in Routee. |

### Viber

| Action | Operation | Description |
| --- | --- | --- |
| [Delete a scheduled Viber campaign](actions/delete-a-scheduled-viber-campaign.md) | delete | Deletes a scheduled Viber campaign from Routee. |
| [Get all Viber Session Messages by a Phone Number](actions/get-all-viber-session-messages-by-a-phone-number.md) | read | Retrieves all Viber session messages by a phone number from Routee. |
| [Get Viber Session Messages by a Session Id](actions/get-viber-session-messages-by-a-session-id.md) | read | Retrieves Viber session messages by a session id from Routee. |
| [Retrieve Viber Single Message by Tracking Id](actions/retrieve-viber-single-message-by-tracking-id.md) | read | Retrieves Viber single message by tracking id from Routee. |
| [Retrieve Viber Trackings by Campaign](actions/retrieve-viber-trackings-by-campaign.md) | read | Retrieves Viber trackings by campaign from Routee. |
| [Send a Viber Campaign](actions/send-a-viber-campaign.md) | create | Sends a Viber campaign with Routee. |
| [Send a Viber Single Message](actions/send-a-viber-single-message.md) | create | Sends a Viber single message with Routee. |
| [Send a Viber Verification Message (OTP)](actions/send-a-viber-verification-message-otp.md) | create | Sends a Viber verification message (OTP) with Routee. |

### Voice Call Handling

| Action | Operation | Description |
| --- | --- | --- |
| [Hangup/reject an active call](actions/hangupreject-an-active-call.md) | update | Hangs up or rejects an active call in Routee. |
| [Send DTMF tones to an active call](actions/send-dtmf-tones-to-an-active-call.md) | create | Sends DTMF tones to an active call with Routee. |
| [Start playing a text-to-speech message to an active call](actions/start-playing-a-text-to-speech-message-to-an-active-call.md) | update | Starts playing a text-to-speech message to an active call in Routee. |
| [Start playing an audio file to an active call](actions/start-playing-an-audio-file-to-an-active-call.md) | update | Starts playing an audio file to an active call in Routee. |
| [Start recording an active call](actions/start-recording-an-active-call.md) | update | Starts recording an active call in Routee. |
| [Stop playing a text-to-speech message to an active call](actions/stop-playing-a-text-to-speech-message-to-an-active-call.md) | delete | Stops playing a text-to-speech message to an active call in Routee. |
| [Stop playing an audio file to an active call](actions/stop-playing-an-audio-file-to-an-active-call.md) | delete | Stops playing an audio file to an active call in Routee. |
| [Stop recording an active call](actions/stop-recording-an-active-call.md) | delete | Stops recording an active call in Routee. |
| [Transfer an active call](actions/transfer-an-active-call.md) | update | Transfers an active call in Routee. |

### Voice Conversation

| Action | Operation | Description |
| --- | --- | --- |
| [Perform a voice conversation](actions/perform-a-voice-conversation.md) | create | Creates a voice conversation in Routee. |
| [Retrieve a Conversation Recording](actions/retrieve-a-conversation-recording.md) | read | Retrieves a conversation recording from Routee. |
| [Retrieve Conversation by TrackingId](actions/retrieve-conversation-by-trackingid.md) | read | Retrieves conversation by tracking ID from Routee. |
| [Retrieve Conversation dial Tracking](actions/retrieve-conversation-dial-tracking.md) | read | Retrieves conversation dial tracking from Routee. |

### Voice Messaging

| Action | Operation | Description |
| --- | --- | --- |
| [Analyze a Voice Campaign](actions/analyze-a-voice-campaign.md) | read | Analyzes a voice campaign in Routee. |
| [Delete a scheduled Voice campaign](actions/delete-a-scheduled-voice-campaign.md) | delete | Deletes a scheduled voice campaign from Routee. |
| [Retrieve Voice Message Tracking](actions/retrieve-voice-message-tracking.md) | read | Retrieves voice message tracking from Routee. |
| [Retrieve Voice Trackings by Campaign](actions/retrieve-voice-trackings-by-campaign.md) | read | Retrieves voice trackings by campaign from Routee. |
| [Send a Voice Campaign](actions/send-a-voice-campaign.md) | create | Sends a voice campaign with Routee. |
| [Track multiple voice messages with filters for a specific time range](actions/track-multiple-voice-messages-with-filters-for-a-specific-time-range.md) | read | Tracks multiple voice messages with filters for a specific time range in Routee. |

### Waymore Api

| Action | Operation | Description |
| --- | --- | --- |
| [Events data API](actions/events-data-api.md) | create | Retrieves event data records from Routee. |
| [Mass API](actions/mass-api.md) | create | Creates a mass data request in Routee. |

### Whatsapp

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Whatsapp Campaign history](actions/retrieve-whatsapp-campaign-history.md) | read | Retrieves WhatsApp campaign history from Routee. |
| [Retrieve Whatsapp Campaign info](actions/retrieve-whatsapp-campaign-info.md) | read | Retrieves WhatsApp campaign info from Routee. |
| [Retrieve Whatsapp template status](actions/retrieve-whatsapp-template-status.md) | read | Retrieves WhatsApp template status from Routee. |
| [Send a Whatsapp campaign](actions/send-a-whatsapp-campaign.md) | create | Sends a WhatsApp campaign with Routee. |
| [Setup Webhook](actions/setup-webhook.md) | update | Sets up a webhook in Routee. |
| [Submit Whatsapp Template for review](actions/submit-whatsapp-template-for-review.md) | create | Submits a WhatsApp template for review in Routee. |

