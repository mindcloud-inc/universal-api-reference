# <img src="https://images.mindcloud.co/apps/icons/sig-parser_1775842595862.png" alt="SigParser logo" width="28" height="28"> SigParser: Universal API

Extract contacts, companies, and relationship data from email activity

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sigParser/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.sigparser.com
- **Vendor API docs:** https://ipaas.sigparser.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sigParser/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Api Key

| Action | Operation | Description |
| --- | --- | --- |
| [Revoke Current API Key](actions/revoke-current-api-key.md) | delete |  |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company By Domain](actions/get-company-by-domain.md) | read |  |
| [List Companies](actions/list-companies.md) | read |  |
| [List Updated Companies](actions/list-updated-companies.md) | read |  |

### Company Interaction

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contact-to-Company Interaction Graph](actions/get-contact-to-company-interaction-graph.md) | read |  |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contact By Email](actions/get-contact-by-email.md) | read |  |
| [List Contacts](actions/list-contacts.md) | read |  |
| [List Contacts By Company Domain](actions/list-contacts-by-company-domain.md) | read |  |
| [List Contacts With Relationship Metrics](actions/list-contacts-with-relationship-metrics.md) | read |  |
| [List Updated Contacts](actions/list-updated-contacts.md) | read |  |
| [Parse Signature From JSON](actions/parse-signature-from-json.md) | read |  |
| [Parse Signature From MIME/EML](actions/parse-signature-from-mime-eml.md) | read |  |
| [Parse Signature From MSG](actions/parse-signature-from-msg.md) | read |  |
| [Upsert Contact](actions/upsert-contact.md) | create |  |

### Contact Interaction

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contact-to-Contact Interaction Graph](actions/get-contact-to-contact-interaction-graph.md) | read |  |

### Email

| Action | Operation | Description |
| --- | --- | --- |
| [Get Email By Message ID](actions/get-email-by-message-id.md) | read |  |
| [List Distinct Emails](actions/list-distinct-emails.md) | read |  |
| [List Emails By Contact](actions/list-emails-by-contact.md) | read |  |
| [List Newly Ingested Emails](actions/list-newly-ingested-emails.md) | read |  |
| [Split Email From MIME/EML](actions/split-email-from-mime-eml.md) | read |  |
| [Split Email From MSG](actions/split-email-from-msg.md) | read |  |

### Meeting

| Action | Operation | Description |
| --- | --- | --- |
| [Get Meeting By ICalUID](actions/get-meeting-by-i-cal-uid.md) | read |  |
| [List Distinct Meetings](actions/list-distinct-meetings.md) | read |  |
| [List Meetings By Attendee Email](actions/list-meetings-by-attendee-email.md) | read |  |
| [List Updated Meetings](actions/list-updated-meetings.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read |  |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create |  |
| [Delete Webhook](actions/delete-webhook.md) | delete |  |
| [Get Webhook By ID](actions/get-webhook-by-id.md) | read |  |
| [List Webhooks](actions/list-webhooks.md) | read |  |

