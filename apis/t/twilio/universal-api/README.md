# <img src="https://images.mindcloud.co/apps/icons/icons8-twilio-96_1772647873034.png" alt="Twilio logo" width="28" height="28"> Twilio: Universal API

Send messages, make calls, verify users, and build communication workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/twilio/latest
- **Category:** Support / Contact Center
- **Actions:** 21
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.twilio.com
- **Vendor API docs:** https://www.twilio.com/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Messages](actions/list-messages.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/twilio/actions/list-messages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (21)

### Channel

| Action | Operation | Description |
| --- | --- | --- |
| [List Messaging Service Channel Senders](actions/list-messaging-service-channel-senders.md) | read | Retrieves messaging service channel senders from Twilio. |

### Location

| Action | Operation | Description |
| --- | --- | --- |
| [Get Available Phone Number Country](actions/get-available-phone-number-country.md) | read | Retrieves available phone number details for a country in Twilio. |
| [List Available Phone Number Countries](actions/list-available-phone-number-countries.md) | read | Retrieves available phone number countries from Twilio. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Get Message](actions/get-message.md) | read | Retrieves a message from Twilio. |
| [List Messages](actions/list-messages.md) | read | Retrieves messages from Twilio. |
| [Send Message](actions/send-message.md) | create | Sends a new message with Twilio. |

### Phone Number

| Action | Operation | Description |
| --- | --- | --- |
| [List Available Phone Numbers Local](actions/list-available-phone-numbers-local.md) | read | Finds available local phone numbers in Twilio. |
| [List Available Phone Numbers Mobile](actions/list-available-phone-numbers-mobile.md) | read | Finds available mobile phone numbers in Twilio. |
| [List Available Phone Numbers Toll-Free](actions/list-available-phone-numbers-toll-free.md) | read | Finds available toll-free phone numbers in Twilio. |
| [List Incoming Phone Numbers](actions/list-incoming-phone-numbers.md) | read | Retrieves incoming phone numbers from Twilio. |
| [List Messaging Service Phone Numbers](actions/list-messaging-service-phone-numbers.md) | read | Retrieves messaging service phone numbers from Twilio. |
| [List Messaging Service Short Codes](actions/list-messaging-service-short-codes.md) | read | Retrieves messaging service short codes from Twilio. |

### Price

| Action | Operation | Description |
| --- | --- | --- |
| [Get Messaging Pricing Country](actions/get-messaging-pricing-country.md) | read | Retrieves messaging pricing for a country from Twilio. |
| [List Messaging Pricing Countries](actions/list-messaging-pricing-countries.md) | read | Retrieves messaging country pricing from Twilio. |

### Service

| Action | Operation | Description |
| --- | --- | --- |
| [Create Messaging Service](actions/create-messaging-service.md) | create | Creates a new messaging service in Twilio. |
| [Delete Messaging Service](actions/delete-messaging-service.md) | delete | Deletes an existing messaging service from Twilio. |
| [Get Messaging Service](actions/get-messaging-service.md) | read | Retrieves a messaging service from Twilio. |
| [List Messaging Service Alpha Senders](actions/list-messaging-service-alpha-senders.md) | read | Retrieves messaging service alpha senders from Twilio. |
| [List Messaging Service Destination Alpha Senders](actions/list-messaging-service-destination-alpha-senders.md) | read | Retrieves messaging service destination alpha senders from Twilio. |
| [List Messaging Services](actions/list-messaging-services.md) | read | Retrieves messaging services from Twilio. |
| [Update Messaging Service](actions/update-messaging-service.md) | update | Updates an existing messaging service in Twilio. |

