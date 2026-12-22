# <img src="https://images.mindcloud.co/apps/icons/561ab462aa85d05668e24808-favicon_1777052244536.png" alt="PrimeGate logo" width="28" height="28"> PrimeGate: Universal API

PrimeGate: Track leads, manage sales, and analyze marketing performance

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/primeGate/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.primegate.io
- **Vendor API docs:** https://www.primegate.io/support/rabota-s-api-primegate

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Leads](actions/list-leads.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/primeGate/actions/list-leads/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contact by City](actions/get-contact-by-city.md) | read |  |
| [Get Contact by Email](actions/get-contact-by-email.md) | read |  |
| [Get Contact by ID](actions/get-contact-by-id.md) | read |  |
| [Get Contact by Name](actions/get-contact-by-name.md) | read |  |
| [Get Contact by Out ID](actions/get-contact-by-out-id.md) | read |  |
| [Get Contact by Phone](actions/get-contact-by-phone.md) | read |  |
| [Get Contact by Session ID](actions/get-contact-by-session-id.md) | read |  |
| [Get Contact by Visitor ID](actions/get-contact-by-visitor-id.md) | read |  |
| [List Contacts](actions/list-contacts.md) | read |  |
| [List Contacts by Ad Campaign](actions/list-contacts-by-ad-campaign.md) | read |  |
| [List Contacts by Source](actions/list-contacts-by-source.md) | read |  |
| [List Contacts by Traffic Channel](actions/list-contacts-by-traffic-channel.md) | read |  |

### Deal

| Action | Operation | Description |
| --- | --- | --- |
| [Get Deal by ID](actions/get-deal-by-id.md) | read |  |
| [Get Deal by Out ID](actions/get-deal-by-out-id.md) | read |  |
| [List Deals](actions/list-deals.md) | read |  |
| [List Deals by Budget](actions/list-deals-by-budget.md) | read |  |
| [List Deals by Lead ID](actions/list-deals-by-lead-id.md) | read |  |
| [List Deals by Pipeline ID](actions/list-deals-by-pipeline-id.md) | read |  |
| [List Deals by Stage ID](actions/list-deals-by-stage-id.md) | read |  |

### Lead

| Action | Operation | Description |
| --- | --- | --- |
| [List Leads](actions/list-leads.md) | read |  |

