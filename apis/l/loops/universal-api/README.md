# <img src="https://images.mindcloud.co/apps/icons/loops_1773747212434.png" alt="Loops logo" width="28" height="28"> Loops: Universal API

Manage contacts, events, and transactional emails in Loops

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/loops/latest
- **Category:** Communication / Email Communications
- **Actions:** 14
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://loops.so
- **Vendor API docs:** https://loops.so/docs/api-reference/intro

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Test API Key](actions/test-api-key.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/loops/actions/test-api-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (14)

### Api Key

| Action | Operation | Description |
| --- | --- | --- |
| [Test API Key](actions/test-api-key.md) | read | Retrieves API key validity details from Loops. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Loops. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes a contact from Loops by email or user ID. |
| [Find Contact](actions/find-contact.md) | read | Finds a contact in Loops by email or user ID. |
| [Update Contact](actions/update-contact.md) | update | Updates or creates a contact in Loops. |

### Contact Property

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact Property](actions/create-contact-property.md) | create | Creates a new contact property in Loops. |
| [List Contact Properties](actions/list-contact-properties.md) | read | Retrieves contact properties from your Loops account. |

### Contact Suppression

| Action | Operation | Description |
| --- | --- | --- |
| [Check Contact Suppression](actions/check-contact-suppression.md) | read | Retrieves contact suppression status from Loops. |
| [Remove Contact Suppression](actions/remove-contact-suppression.md) | delete | Deletes contact suppression from Loops by email or user ID. |

### Dedicated Sending Ip

| Action | Operation | Description |
| --- | --- | --- |
| [List Dedicated Sending IP Addresses](actions/list-dedicated-sending-ip-addresses.md) | read | Retrieves dedicated sending IP addresses from Loops. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Send Event](actions/send-event.md) | create | Creates an event in Loops for a contact. |

### Mailing List

| Action | Operation | Description |
| --- | --- | --- |
| [List Mailing Lists](actions/list-mailing-lists.md) | read | Retrieves mailing lists from your Loops account. |

### Transactional Email

| Action | Operation | Description |
| --- | --- | --- |
| [List Transactional Emails](actions/list-transactional-emails.md) | read | Retrieves transactional emails from your Loops account. |
| [Send Transactional Email](actions/send-transactional-email.md) | create | Creates a transactional email send in Loops. |

