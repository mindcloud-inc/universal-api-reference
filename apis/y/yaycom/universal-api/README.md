# <img src="https://images.mindcloud.co/apps/icons/yaycom_1774457492440.png" alt="Yay.com logo" width="28" height="28"> Yay.com: Universal API

Manage Yay VoIP accounts, users, and phone numbers

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/yaycom/latest
- **Category:** Support / Contact Center
- **Actions:** 39
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.yay.com/
- **Vendor API docs:** https://www.yay.com/voip/api-docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Balance](actions/get-account-balance.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/yaycom/actions/get-account-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (39)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Balance](actions/get-account-balance.md) | read | Retrieves the account balance from Yay.com. |

### Call Flow

| Action | Operation | Description |
| --- | --- | --- |
| [List Call Flows](actions/list-call-flows.md) | read | Retrieves call flows from Yay.com. |

### Call Flow Extension

| Action | Operation | Description |
| --- | --- | --- |
| [Get Next Call Flow Extension](actions/get-next-call-flow-extension.md) | read | Retrieves the next call flow extension from Yay.com. |

### Call Pack

| Action | Operation | Description |
| --- | --- | --- |
| [List Call Packs](actions/list-call-packs.md) | read | Retrieves call packs from Yay.com. |

### Call Recording Retention

| Action | Operation | Description |
| --- | --- | --- |
| [Get Call Recording Retention](actions/get-call-recording-retention.md) | read | Retrieves call recording retention from Yay.com. |

### Call Restriction Pattern

| Action | Operation | Description |
| --- | --- | --- |
| [List Call Restriction Patterns](actions/list-call-restriction-patterns.md) | read | Retrieves call restriction patterns from Yay.com. |

### Call Statistics Schedule

| Action | Operation | Description |
| --- | --- | --- |
| [List Call Statistics Schedules](actions/list-call-statistics-schedules.md) | read | Retrieves call statistics schedules from Yay.com. |

### Department

| Action | Operation | Description |
| --- | --- | --- |
| [List Departments](actions/list-departments.md) | read | Retrieves departments from Yay.com. |

### Emergency Address

| Action | Operation | Description |
| --- | --- | --- |
| [List Emergency Addresses](actions/list-emergency-addresses.md) | read | Retrieves emergency addresses from Yay.com. |

### Hunt Group

| Action | Operation | Description |
| --- | --- | --- |
| [List Hunt Groups](actions/list-hunt-groups.md) | read | Retrieves hunt groups from Yay.com. |

### Hunt Group Extension

| Action | Operation | Description |
| --- | --- | --- |
| [Get Next Hunt Group Extension](actions/get-next-hunt-group-extension.md) | read | Retrieves the next hunt group extension from Yay.com. |

### International Call Restriction Exception

| Action | Operation | Description |
| --- | --- | --- |
| [List Allowed International Call Exceptions](actions/list-allowed-international-call-exceptions.md) | read | Retrieves allowed international call exceptions from Yay.com. |

### Maximum Call Cost Restriction

| Action | Operation | Description |
| --- | --- | --- |
| [Get Maximum Call Cost Restriction](actions/get-maximum-call-cost-restriction.md) | read | Retrieves the maximum call cost restriction from Yay.com. |

### Message Flow

| Action | Operation | Description |
| --- | --- | --- |
| [List Message Flows](actions/list-message-flows.md) | read | Retrieves message flows from Yay.com. |

### Missed Call Notification

| Action | Operation | Description |
| --- | --- | --- |
| [List Missed Call Notifications](actions/list-missed-call-notifications.md) | read | Retrieves missed call notifications from Yay.com. |

### Number Address

| Action | Operation | Description |
| --- | --- | --- |
| [List Number Addresses](actions/list-number-addresses.md) | read | Retrieves number addresses from Yay.com. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Get Next Mailbox Menu Extension](actions/get-next-mailbox-menu-extension.md) | read | Retrieves the next mailbox menu extension from Yay.com. |
| [List Caller ID Requests](actions/list-caller-id-requests.md) | read | Retrieves caller ID requests from Yay.com. |
| [List Caller IDs](actions/list-caller-ids.md) | read | Retrieves caller IDs from Yay.com. |
| [List Documents](actions/list-documents.md) | read | Retrieves documents from Yay.com. |
| [List Integrations](actions/list-integrations.md) | read | Retrieves integrations from Yay.com. |
| [List Mailbox Menus](actions/list-mailbox-menus.md) | read | Retrieves mailbox menus from Yay.com. |
| [List Mailboxes](actions/list-mailboxes.md) | read | Retrieves mailboxes from Yay.com. |
| [List Phone Books](actions/list-phone-books.md) | read | Retrieves phone books from Yay.com. |
| [List Playlists](actions/list-playlists.md) | read | Retrieves playlists from Yay.com. |
| [List Provisioning Devices](actions/list-provisioning-devices.md) | read | Retrieves provisioning devices from Yay.com. |
| [List Short Codes](actions/list-short-codes.md) | read | Retrieves short codes from Yay.com. |
| [List Sounds](actions/list-sounds.md) | read | Retrieves sounds from Yay.com. |
| [List Speed Dials](actions/list-speed-dials.md) | read | Retrieves speed dials from Yay.com. |
| [List Storefronts](actions/list-storefronts.md) | read | Retrieves storefronts from Yay.com. |
| [List VoIP Trunks](actions/list-voip-trunks.md) | read | Retrieves VoIP trunks from Yay.com. |

### Phone Number

| Action | Operation | Description |
| --- | --- | --- |
| [List Phone Numbers](actions/list-phone-numbers.md) | read | Retrieves phone numbers from Yay.com. |

### Reseller Address

| Action | Operation | Description |
| --- | --- | --- |
| [List Reseller Addresses](actions/list-reseller-addresses.md) | read | Retrieves reseller addresses from Yay.com. |

### Reseller User

| Action | Operation | Description |
| --- | --- | --- |
| [List Reseller Users](actions/list-reseller-users.md) | read | Retrieves reseller users from Yay.com. |

### Sip User

| Action | Operation | Description |
| --- | --- | --- |
| [List SIP Users](actions/list-sip-users.md) | read | Retrieves SIP users from Yay.com. |

### Sip User Extension

| Action | Operation | Description |
| --- | --- | --- |
| [Get Next SIP User Extension](actions/get-next-sip-user-extension.md) | read | Retrieves the next SIP user extension from Yay.com. |

### Sip User Status

| Action | Operation | Description |
| --- | --- | --- |
| [List SIP User Statuses](actions/list-sip-user-statuses.md) | read | Retrieves SIP user statuses from Yay.com. |

### Sub Reseller

| Action | Operation | Description |
| --- | --- | --- |
| [List Sub Resellers](actions/list-sub-resellers.md) | read | Retrieves sub resellers from Yay.com. |

### Time Diary

| Action | Operation | Description |
| --- | --- | --- |
| [List Time Diaries](actions/list-time-diaries.md) | read | Retrieves time diaries from Yay.com. |

