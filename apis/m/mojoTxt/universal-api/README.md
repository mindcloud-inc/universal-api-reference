# <img src="https://images.mindcloud.co/apps/icons/images-8_1774455381900.jpeg" alt="MojoTxt logo" width="28" height="28"> MojoTxt: Universal API

Send texts, manage subscribers, and track donations and lists

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/mojoTxt/latest
- **Category:** Support / Contact Center
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://mojotxt.com
- **Vendor API docs:** https://app.mojotxt.com/api/docs/v1/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Export Donations](actions/export-donations.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mojoTxt/actions/export-donations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "donationIdOrKeyword": "string",
    "phoneNumber": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## Actions (20)

### Donation Export

| Action | Operation | Description |
| --- | --- | --- |
| [Export Donations](actions/export-donations.md) | read | Retrieves a donation export from MojoTxt. |

### Donation Keyword

| Action | Operation | Description |
| --- | --- | --- |
| [Create Donation Keyword](actions/create-donation-keyword.md) | create | Creates a donation keyword in MojoTxt. |
| [Delete Donation](actions/delete-donation.md) | delete | Deletes a donation from MojoTxt. |
| [Get Donation](actions/get-donation.md) | read | Retrieves a donation from MojoTxt. |
| [List Donations](actions/list-donations.md) | read | Retrieves donations for a MojoTxt phone number. |
| [Update Donation Keyword](actions/update-donation-keyword.md) | update | Updates a donation keyword in MojoTxt. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Create Message](actions/create-message.md) | create | Creates a message in MojoTxt. |
| [Delete Message](actions/delete-message.md) | delete | Deletes a message from MojoTxt. |
| [Get Message](actions/get-message.md) | read | Retrieves a message from MojoTxt. |
| [List Messages](actions/list-messages.md) | read | Retrieves messages for a MojoTxt phone number. |
| [Update Message](actions/update-message.md) | update | Updates a message in MojoTxt. |

### Message Log

| Action | Operation | Description |
| --- | --- | --- |
| [List Message Log](actions/list-message-log.md) | read | Retrieves a message log from MojoTxt. |

### Phone Number

| Action | Operation | Description |
| --- | --- | --- |
| [List Phone Numbers](actions/list-phone-numbers.md) | read | Retrieves phone numbers from MojoTxt. |

### Subscriber

| Action | Operation | Description |
| --- | --- | --- |
| [List Phone Number Subscribers](actions/list-phone-number-subscribers.md) | read | Retrieves subscribers for a MojoTxt phone number. |
| [List Subscribers](actions/list-subscribers.md) | read | Retrieves subscribers from MojoTxt. |

### Subscription List

| Action | Operation | Description |
| --- | --- | --- |
| [Create Subscription List](actions/create-subscription-list.md) | create | Creates a subscription list in MojoTxt. |
| [Delete Subscription List](actions/delete-subscription-list.md) | delete | Deletes a subscription list from MojoTxt. |
| [Get Subscription List](actions/get-subscription-list.md) | read | Retrieves a subscription list from MojoTxt. |
| [List Subscription Lists](actions/list-subscription-lists.md) | read | Retrieves subscription lists from MojoTxt. |
| [Update Subscription List](actions/update-subscription-list.md) | update | Updates a subscription list in MojoTxt. |

