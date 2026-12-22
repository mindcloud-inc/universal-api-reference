# <img src="https://images.mindcloud.co/apps/icons/images_1775591521780.png" alt="Novofon logo" width="28" height="28"> Novofon: Universal API

Novofon provides virtual PBX, SIP, callback, call statistics, call recordings, and direct-number operations for business telephony workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/novofon/latest
- **Category:** Support / Contact Center
- **Actions:** 18
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.novofon.com
- **Vendor API docs:** https://novofon.com/instructions/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Balance](actions/get-balance.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/novofon/actions/get-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (18)

### Billing

| Action | Operation | Description |
| --- | --- | --- |
| [Get Balance](actions/get-balance.md) | read | Retrieves account balance from Novofon. |

### Call Requests

| Action | Operation | Description |
| --- | --- | --- |
| [Request Callback](actions/request-callback.md) | create | Creates a callback request in Novofon. |
| [Request Check Number](actions/request-check-number.md) | create | Creates a number check request in Novofon. |

### Direct Numbers

| Action | Operation | Description |
| --- | --- | --- |
| [Get Direct Number](actions/get-direct-number.md) | read | Retrieves a direct number from Novofon. |
| [List Direct Number Countries](actions/list-direct-number-countries.md) | read | Retrieves direct number countries from Novofon. |
| [List Direct Numbers](actions/list-direct-numbers.md) | read | Retrieves direct numbers from Novofon. |

### Pbx

| Action | Operation | Description |
| --- | --- | --- |
| [Get PBX Internal Status](actions/get-pbx-internal-status.md) | read | Retrieves PBX internal status from Novofon. |
| [List PBX Internal Numbers](actions/list-pbx-internal-numbers.md) | read | Retrieves PBX internal numbers from Novofon. |

### Recordings

| Action | Operation | Description |
| --- | --- | --- |
| [Request Call Recording](actions/request-call-recording.md) | read | Retrieves call recording links from Novofon. |

### Sip

| Action | Operation | Description |
| --- | --- | --- |
| [Get SIP Status](actions/get-sip-status.md) | read | Retrieves SIP status from Novofon. |
| [List SIP Numbers](actions/list-sip-numbers.md) | read | Retrieves SIP numbers from Novofon. |

### Statistics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Call Statistics](actions/get-call-statistics.md) | read | Retrieves call statistics from Novofon. |
| [Get Callback Widget Statistics](actions/get-callback-widget-statistics.md) | read | Retrieves callback widget statistics from Novofon. |
| [Get Incoming Call Statistics](actions/get-incoming-call-statistics.md) | read | Retrieves incoming call statistics from Novofon. |
| [Get PBX Call Statistics](actions/get-pbx-call-statistics.md) | read | Retrieves PBX call statistics from Novofon. |

### System

| Action | Operation | Description |
| --- | --- | --- |
| [Get Timezone](actions/get-timezone.md) | read | Retrieves account timezone details from Novofon. |
| [List Currencies](actions/list-currencies.md) | read | Retrieves supported currencies from Novofon. |
| [List Languages](actions/list-languages.md) | read | Retrieves supported languages from Novofon. |

