# Infobip: Get Email Suppressions



```
POST https://connect.mindcloud.co/v2/universal/apps/infobip/actions/get-email-suppressions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Infobip `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/infobip/actions/get-email-suppressions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "domainName": "Ava Chen",
    "type": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/infobip/actions/get-email-suppressions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "domainName": "Ava Chen",
      "type": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `domainName` | string | yes | Name of the requested domain. |
| `type` | string | yes | Type of suppression. |
| `emailAddress` | string | no | Email address that is suppressed. |
| `recipientDomain` | string | no | Recipient domain that is suppressed. |
| `createdDateFrom` | date | no | Start date for searching suppressions. |
| `createdDateTo` | date | no | End date for searching suppressions. |
| `page` | number | no | Requested page number. |
| `size` | number | no | Requested page size. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "paging": {
        "page": 1,
        "size": 1
      },
      "results": {
        "createdDate": "2026-05-07T12:00:00.000Z",
        "domainName": "Ava Chen",
        "emailAddress": "ava@example.com",
        "reason": "string",
        "type": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `paging` | object |  |
| `paging.page` | number |  |
| `paging.size` | number |  |
| `results` | array<object> |  |
| `results.createdDate` | date |  |
| `results.domainName` | string |  |
| `results.emailAddress` | string |  |
| `results.reason` | string |  |
| `results.type` | string |  |

## Native endpoint

Through the native Infobip API, this operation is `GET /email/1/suppressions` (base URL `https://rkpzwe.api.infobip.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-email-suppressions.md) for the provider-specific parameters and requirements.

