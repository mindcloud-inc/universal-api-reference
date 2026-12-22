# <img src="https://images.mindcloud.co/apps/icons/crexendo_1774984619190.png" alt="Crexendo logo" width="28" height="28"> Crexendo: Universal API

Crexendo provides NS API-powered cloud communications and contact-center operations for domains, users, devices, calling, contacts, messaging, meetings, and numbering.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/crexendo/latest
- **Category:** Support / Contact Center
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.crexendo.com
- **Vendor API docs:** https://docs.ns-api.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Domains](actions/list-domains.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/crexendo/actions/list-domains/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (30)

### Address

| Action | Operation | Description |
| --- | --- | --- |
| [List Domain Addresses](actions/list-domain-addresses.md) | read | Retrieves addresses for a domain in Crexendo. |
| [List User Addresses](actions/list-user-addresses.md) | read | Retrieves addresses for a user in Crexendo. |

### Agent

| Action | Operation | Description |
| --- | --- | --- |
| [List Domain Agents](actions/list-domain-agents.md) | read | Retrieves agents for a domain in Crexendo. |

### Answer Rule

| Action | Operation | Description |
| --- | --- | --- |
| [List My Answer Rules](actions/list-my-answer-rules.md) | read | Retrieves your answer rules from Crexendo. |

### Api Key

| Action | Operation | Description |
| --- | --- | --- |
| [Get API Key Info](actions/get-api-key-info.md) | read | Retrieves API key info from Crexendo. |

### Call

| Action | Operation | Description |
| --- | --- | --- |
| [Count Domain Active Calls](actions/count-domain-active-calls.md) | read | Retrieves an active call count for a domain in Crexendo. |
| [List Domain Active Calls](actions/list-domain-active-calls.md) | read | Retrieves active calls for a domain in Crexendo. |
| [List User Active Calls](actions/list-user-active-calls.md) | read | Retrieves active calls for a user in Crexendo. |

### Call Queue

| Action | Operation | Description |
| --- | --- | --- |
| [List Call Queues](actions/list-call-queues.md) | read | Retrieves call queues for a domain in Crexendo. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Count User Contacts](actions/count-user-contacts.md) | read | Retrieves a contact count for a user in Crexendo. |
| [List Domain Contacts](actions/list-domain-contacts.md) | read | Retrieves contacts for a domain in Crexendo. |
| [List My Contacts](actions/list-my-contacts.md) | read | Retrieves your contacts from Crexendo. |
| [List User Contacts](actions/list-user-contacts.md) | read | Retrieves contacts for a user in Crexendo. |

### Device

| Action | Operation | Description |
| --- | --- | --- |
| [List User Devices](actions/list-user-devices.md) | read | Retrieves devices for a user in Crexendo. |

### Domain

| Action | Operation | Description |
| --- | --- | --- |
| [Check Domain Exists](actions/check-domain-exists.md) | read | Checks whether a domain exists in Crexendo. |
| [Count Domains](actions/count-domains.md) | read | Retrieves a domain count from Crexendo. |
| [Get Domain](actions/get-domain.md) | read | Retrieves a domain from Crexendo. |
| [Get Domain Billing Summary](actions/get-domain-billing-summary.md) | read | Retrieves a domain billing summary from Crexendo. |
| [Get My Domain Info](actions/get-my-domain-info.md) | read | Retrieves your domain info from Crexendo. |
| [List Domains](actions/list-domains.md) | read | Retrieves domains from Crexendo. |

### Meeting

| Action | Operation | Description |
| --- | --- | --- |
| [List User Meetings](actions/list-user-meetings.md) | read | Retrieves meetings for a user in Crexendo. |

### Phone Number

| Action | Operation | Description |
| --- | --- | --- |
| [List Domain Phone Numbers](actions/list-domain-phone-numbers.md) | read | Retrieves phone numbers for a domain in Crexendo. |
| [List Phone Numbers](actions/list-phone-numbers.md) | read | Retrieves phone numbers from Crexendo. |

### Site

| Action | Operation | Description |
| --- | --- | --- |
| [List Sites](actions/list-sites.md) | read | Retrieves sites for a domain in Crexendo. |

### Sms Number

| Action | Operation | Description |
| --- | --- | --- |
| [List Domain SMS Numbers](actions/list-domain-sms-numbers.md) | read | Retrieves SMS numbers for a domain in Crexendo. |
| [List User SMS Numbers](actions/list-user-sms-numbers.md) | read | Retrieves SMS numbers for a user in Crexendo. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Count Users](actions/count-users.md) | read | Retrieves a user count for a domain in Crexendo. |
| [Get My User](actions/get-my-user.md) | read | Retrieves your user info from Crexendo. |
| [Get User](actions/get-user.md) | read | Retrieves a user from Crexendo. |
| [List Users](actions/list-users.md) | read | Retrieves users for a domain in Crexendo. |

