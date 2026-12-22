# Signaturit: List Event Hooks

Retrieves event hooks from Signaturit.

```
POST https://connect.mindcloud.co/v2/universal/apps/signaturit/actions/list-event-hooks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Signaturit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/signaturit/actions/list-event-hooks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/signaturit/actions/list-event-hooks/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `page` | number | no | Page number to fetch. Defaults to 1. Default: `1`. Example: `1`. |
| `status` | list<number> | no | One or more event-hook HTTP status codes to match. Accepts multiple values as an array. Example: `200`. |
| `method` | list<string> | no | One or more HTTP methods to match, for example POST or GET. Accepts multiple values as an array. Example: `POST`. |
| `search` | string | no | Search string to match event-hook records. Example: `email_`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `date` | string | no | Stringified JSON date range like {"from":"2023-03-01","to":"2023-03-28"}. Example: `[object Object]`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `total` | number |  |

## Native endpoint

Through the native Signaturit API, this operation is `GET /event-hooks` (base URL `https://api.sandbox.signaturit.com/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-event-hooks.md) for the provider-specific parameters and requirements.

