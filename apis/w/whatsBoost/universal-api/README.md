# <img src="https://images.mindcloud.co/apps/icons/whats-boost_1776272333750.png" alt="WhatsBoost logo" width="28" height="28"> WhatsBoost: Universal API

WhatsBoost lets you send SMS, WhatsApp, OTP, and USSD requests and manage related campaigns, contacts, devices, and account resources through the WhatsBoost REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/whatsBoost/latest
- **Category:** Communication / Team Messaging
- **Actions:** 54
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://whatsboost.net
- **Vendor API docs:** https://whatsboost.net/developer

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Devices](actions/get-devices.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/whatsBoost/actions/get-devices/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (54)

### Bulk Sms

| Action | Operation | Description |
| --- | --- | --- |
| [Send Bulk SMS](actions/send-bulk-sms.md) | create | Sends bulk SMS messages from WhatsBoost. |

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [Delete SMS Campaign](actions/delete-sms-campaign.md) | delete | Deletes an SMS campaign from WhatsBoost. |
| [Delete WhatsApp Campaign](actions/delete-whats-app-campaign.md) | delete | Deletes a WhatsApp campaign from WhatsBoost. |
| [Get SMS Campaigns](actions/get-sms-campaigns.md) | read | Retrieves SMS campaigns from WhatsBoost. |
| [Get WhatsApp Campaigns](actions/get-whats-app-campaigns.md) | read | Retrieves WhatsApp campaigns from WhatsBoost. |
| [Start SMS Campaign](actions/start-sms-campaign.md) | update | Starts an SMS campaign in WhatsBoost. |
| [Start WhatsApp Campaign](actions/start-whats-app-campaign.md) | update | Starts a WhatsApp campaign in WhatsBoost. |
| [Stop SMS Campaign](actions/stop-sms-campaign.md) | update | Stops an SMS campaign in WhatsBoost. |
| [Stop WhatsApp Campaign](actions/stop-whats-app-campaign.md) | update | Stops a WhatsApp campaign in WhatsBoost. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in WhatsBoost. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from WhatsBoost. |
| [Get Contacts](actions/get-contacts.md) | read | Retrieves contacts from WhatsBoost. |
| [Get WhatsApp Group Contacts](actions/get-whats-app-group-contacts.md) | read | Retrieves WhatsApp group contacts from WhatsBoost. |

### Devices

| Action | Operation | Description |
| --- | --- | --- |
| [Get Devices](actions/get-devices.md) | read | Retrieves devices from WhatsBoost. |

### Gateway Rate

| Action | Operation | Description |
| --- | --- | --- |
| [Get Gateway Rates](actions/get-gateway-rates.md) | read | Retrieves gateway rates from WhatsBoost. |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [Create Group](actions/create-group.md) | create | Creates a new group in WhatsBoost. |
| [Delete Group](actions/delete-group.md) | delete | Deletes an existing group from WhatsBoost. |
| [Get Groups](actions/get-groups.md) | read | Retrieves groups from WhatsBoost. |
| [Get WhatsApp Groups](actions/get-whats-app-groups.md) | read | Retrieves WhatsApp groups from WhatsBoost. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Received Chat](actions/delete-received-chat.md) | delete | Deletes a received chat from WhatsBoost. |
| [Delete Received Message](actions/delete-received-message.md) | delete | Deletes a received message from WhatsBoost. |
| [Delete Sent Chat](actions/delete-sent-chat.md) | delete | Deletes a sent chat from WhatsBoost. |
| [Delete Sent Message](actions/delete-sent-message.md) | delete | Deletes a sent message from WhatsBoost. |
| [Get Pending Chats](actions/get-pending-chats.md) | read | Retrieves pending chats from WhatsBoost. |
| [Get Pending Messages](actions/get-pending-messages.md) | read | Retrieves pending messages from WhatsBoost. |
| [Get Received Chats](actions/get-received-chats.md) | read | Retrieves received chats from WhatsBoost. |
| [Get Received Messages](actions/get-received-messages.md) | read | Retrieves received messages from WhatsBoost. |
| [Get Sent Chats](actions/get-sent-chats.md) | read | Retrieves sent chats from WhatsBoost. |
| [Get Sent Messages](actions/get-sent-messages.md) | read | Retrieves sent messages from WhatsBoost. |
| [Get Single Chat](actions/get-single-chat.md) | read | Retrieves a chat by ID from WhatsBoost. |
| [Get Single Message](actions/get-single-message.md) | read | Retrieves a message by ID from WhatsBoost. |
| [Send Bulk Chats](actions/send-bulk-chats.md) | create | Sends bulk chat messages from WhatsBoost. |
| [Send Single Chat](actions/send-single-chat.md) | create | Sends a single chat message from WhatsBoost. |

### Notifications

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Android Notification](actions/delete-android-notification.md) | delete | Deletes an Android notification from WhatsBoost. |

### Otp Request

| Action | Operation | Description |
| --- | --- | --- |
| [Send OTP](actions/send-otp.md) | create | Sends a one-time password from WhatsBoost. |

### Otp Verification

| Action | Operation | Description |
| --- | --- | --- |
| [Verify OTP](actions/verify-otp.md) | read | Verifies a one-time password in WhatsBoost. |

### Partner Earning

| Action | Operation | Description |
| --- | --- | --- |
| [Get Partner Earnings](actions/get-partner-earnings.md) | read | Retrieves partner earnings from WhatsBoost. |

### Phone Numbers

| Action | Operation | Description |
| --- | --- | --- |
| [Validate a WhatsApp phone number](actions/validate-a-whats-app-phone-number.md) | read | Validates a WhatsApp phone number in WhatsBoost. |

### Shortener

| Action | Operation | Description |
| --- | --- | --- |
| [Get Shorteners](actions/get-shorteners.md) | read | Retrieves shorteners from WhatsBoost. |

### Single Sms

| Action | Operation | Description |
| --- | --- | --- |
| [Send Single SMS](actions/send-single-sms.md) | create | Sends a single SMS from WhatsBoost. |

### Subscription Plans

| Action | Operation | Description |
| --- | --- | --- |
| [Get Subscription Package](actions/get-subscription-package.md) | read | Retrieves the subscription package from WhatsBoost. |

### Subscriptions

| Action | Operation | Description |
| --- | --- | --- |
| [Get Remaining Credits](actions/get-remaining-credits.md) | read | Retrieves remaining credits from WhatsBoost. |

### Unsubscribed Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Unsubscribed](actions/delete-unsubscribed.md) | delete | Deletes an unsubscribed contact from WhatsBoost. |
| [Get Unsubscribed](actions/get-unsubscribed.md) | read | Retrieves unsubscribed contacts from WhatsBoost. |

### Ussd Request

| Action | Operation | Description |
| --- | --- | --- |
| [Delete USSD Request](actions/delete-ussd-request.md) | delete | Deletes a USSD request from WhatsBoost. |
| [Get USSD Requests](actions/get-ussd-requests.md) | read | Retrieves USSD requests from WhatsBoost. |
| [Send USSD Request](actions/send-ussd-request.md) | create | Sends a USSD request from WhatsBoost. |

### Whatsapp Account

| Action | Operation | Description |
| --- | --- | --- |
| [Delete WhatsApp Account](actions/delete-whats-app-account.md) | delete | Deletes a WhatsApp account from WhatsBoost. |
| [Get Accounts](actions/get-accounts.md) | read | Retrieves WhatsApp accounts from WhatsBoost. |
| [Get WhatsApp information after linking](actions/get-whats-app-information-after-linking.md) | read | Retrieves WhatsApp account info after linking in WhatsBoost. |
| [Link WhatsApp Account](actions/link-whats-app-account.md) | create | Links a WhatsApp account in WhatsBoost. |
| [Relink WhatsApp Account](actions/relink-whats-app-account.md) | create | Relinks a WhatsApp account in WhatsBoost. |

### Whatsapp Qr

| Action | Operation | Description |
| --- | --- | --- |
| [Get WhatsApp QR Image](actions/get-whats-app-qr-image.md) | read | Retrieves a WhatsApp QR image from WhatsBoost. |

### Whatsapp Server

| Action | Operation | Description |
| --- | --- | --- |
| [Get WhatsApp Servers](actions/get-whats-app-servers.md) | read | Retrieves WhatsApp servers from WhatsBoost. |

