# <img src="https://images.mindcloud.co/apps/icons/id4zyx29d1-logos_1774631163485.png" alt="SMSGlobal logo" width="28" height="28"> SMSGlobal: Universal API

Send SMSGlobal messages and manage contacts, groups, and account settings

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sMSGlobal/latest
- **Category:** Support / Contact Center
- **Actions:** 17
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.smsglobal.com
- **Vendor API docs:** https://www.smsglobal.com/rest-api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User Contact Details](actions/get-user-contact-details.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sMSGlobal/actions/get-user-contact-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (17)

### Auto Top-up

| Action | Operation | Description |
| --- | --- | --- |
| [Get Auto Top-up](actions/get-auto-top-up.md) | read | Retrieves auto top-up settings for the SMSGlobal account. |

### Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Credit Balance](actions/get-credit-balance.md) | read | Retrieves the SMSGlobal account credit balance. |
| [Get Low Balance Alerts](actions/get-low-balance-alerts.md) | read | Retrieves low balance alert settings for the SMSGlobal account. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from SMSGlobal by ID. |
| [List Group Contacts](actions/list-group-contacts.md) | read | Retrieves contacts from an SMSGlobal contact group. |

### Dedicated Number

| Action | Operation | Description |
| --- | --- | --- |
| [List Dedicated Numbers](actions/list-dedicated-numbers.md) | read | Retrieves dedicated numbers from the SMSGlobal account. |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Get Group](actions/get-group.md) | read | Retrieves a contact group from SMSGlobal by ID. |
| [List Groups](actions/list-groups.md) | read | Retrieves contact groups from the SMSGlobal account. |

### Incoming Message

| Action | Operation | Description |
| --- | --- | --- |
| [List Incoming Messages](actions/list-incoming-messages.md) | read | Retrieves incoming messages from the SMSGlobal account. |

### Number

| Action | Operation | Description |
| --- | --- | --- |
| [List Pending Verified Numbers](actions/list-pending-verified-numbers.md) | read | Retrieves pending verified numbers from the SMSGlobal account. |
| [List Verified Numbers](actions/list-verified-numbers.md) | read | Retrieves verified numbers from the SMSGlobal account. |

### Optout

| Action | Operation | Description |
| --- | --- | --- |
| [List Opt-Outs](actions/list-opt-outs.md) | read | Retrieves opted-out numbers from the SMSGlobal account. |

### Outgoing Message

| Action | Operation | Description |
| --- | --- | --- |
| [List Outgoing Messages](actions/list-outgoing-messages.md) | read | Retrieves outgoing messages from the SMSGlobal account. |

### Pools

| Action | Operation | Description |
| --- | --- | --- |
| [List Shared Pools](actions/list-shared-pools.md) | read | Retrieves shared pools from the SMSGlobal account. |

### Sender Id

| Action | Operation | Description |
| --- | --- | --- |
| [List Sender IDs](actions/list-sender-ids.md) | read | Retrieves sender IDs from the SMSGlobal account. |

### User Billing Details

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Billing Details](actions/get-user-billing-details.md) | read | Retrieves billing details for the authenticated SMSGlobal account. |

### User Contact Details

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Contact Details](actions/get-user-contact-details.md) | read | Retrieves contact details for the authenticated SMSGlobal account. |

