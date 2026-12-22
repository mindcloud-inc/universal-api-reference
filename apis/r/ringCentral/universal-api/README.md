# <img src="https://images.mindcloud.co/apps/icons/ring-central-icon_1782394384150.png" alt="RingCentral logo" width="28" height="28"> RingCentral: Universal API

RingCentral through the MindCloud Universal API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/ringCentral/latest
- **Category:** Support / Contact Center
- **Actions:** 15
- **OpenAPI specification:** [openapi.json](openapi.json)

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Info](actions/get-account-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ringCentral/actions/get-account-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (15)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Info](actions/get-account-info.md) | read | Retrieves the current RingCentral account information. |

### Call Log

| Action | Operation | Description |
| --- | --- | --- |
| [List Company Call Records](actions/list-company-call-records.md) | read | Returns call log records filtered by parameters specified. |
| [List User Call Records](actions/list-user-call-records.md) | read | Returns call log records filtered by parameters specified. |

### Call Queue

| Action | Operation | Description |
| --- | --- | --- |
| [Get Call Queue](actions/get-call-queue.md) | read | Retrieves a call queue from a RingCentral account. |
| [List Call Queues](actions/list-call-queues.md) | read | Retrieves call queues from a RingCentral account. |

### Call Recording

| Action | Operation | Description |
| --- | --- | --- |
| [Get Call Recording](actions/get-call-recording.md) | read | Returns call recordings by ID(s). |
| [Get Call Recording Content](actions/get-call-recording-content.md) | read | Returns media content of a call recording (audio/mpeg or audio/wav) |

### Extension

| Action | Operation | Description |
| --- | --- | --- |
| [Get Extension](actions/get-extension.md) | read | Retrieves an extension from a RingCentral account. |
| [List Extensions](actions/list-extensions.md) | read | Retrieves extensions from a RingCentral account. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Message](actions/delete-message.md) | delete | Deletes a message from a RingCentral extension. |
| [Get Message](actions/get-message.md) | read | Retrieves a message from a RingCentral extension. |
| [List Messages](actions/list-messages.md) | read | Retrieves messages from a RingCentral extension. |
| [Send SMS](actions/send-sms.md) | create | Sends an SMS message from a RingCentral extension. |

### Phone Number

| Action | Operation | Description |
| --- | --- | --- |
| [List Company Phone Numbers](actions/list-company-phone-numbers.md) | read | Retrieves company phone numbers from RingCentral. |
| [List Extension Phone Numbers](actions/list-extension-phone-numbers.md) | read | Retrieves phone numbers for a RingCentral extension. |

