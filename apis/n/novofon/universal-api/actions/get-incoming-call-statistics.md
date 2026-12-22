# Novofon: Get Incoming Call Statistics

Retrieves incoming call statistics from Novofon.

```
POST https://connect.mindcloud.co/v2/universal/apps/novofon/actions/get-incoming-call-statistics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Novofon `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/novofon/actions/get-incoming-call-statistics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/novofon/actions/get-incoming-call-statistics/run', {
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
| `end` | string | no | Optional statistics window end in `YYYY-MM-DD HH:MM:SS` format. |
| `limit` | string | no | Optional maximum number of rows to return. Docs say the provider maximum is 1000. |
| `sip` | string | no | Optional SIP number filter. |
| `skip` | string | no | Optional number of rows to skip for pagination. |
| `start` | string | no | Optional statistics window start in `YYYY-MM-DD HH:MM:SS` format. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "end": "2026-05-07T12:00:00.000Z",
      "start": "2026-05-07T12:00:00.000Z",
      "stats": [
        {}
      ],
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `end` | date |  |
| `start` | date |  |
| `stats` | array<object> |  |
| `status` | string |  |

## Native endpoint

Through the native Novofon API, this operation is `GET /v1/statistics/incoming-calls/` (base URL `https://api.novofon.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-incoming-call-statistics.md) for the provider-specific parameters and requirements.

