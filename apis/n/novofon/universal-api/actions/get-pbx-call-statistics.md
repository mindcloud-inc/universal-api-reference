# Novofon: Get PBX Call Statistics

Retrieves PBX call statistics from Novofon.

```
POST https://connect.mindcloud.co/v2/universal/apps/novofon/actions/get-pbx-call-statistics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Novofon `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/novofon/actions/get-pbx-call-statistics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "version": "2"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/novofon/actions/get-pbx-call-statistics/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "version": "2"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `callType` | string | no | Optional call direction filter. Docs list `in` for inbound and `out` for outbound. |
| `end` | string | no | Optional statistics window end in `YYYY-MM-DD HH:MM:SS` format. |
| `limit` | string | no | Optional maximum number of rows to return. Docs say the provider maximum is 1000. |
| `skip` | string | no | Optional number of rows to skip for pagination. |
| `start` | string | no | Optional statistics window start in `YYYY-MM-DD HH:MM:SS` format. |
| `version` | string | yes | PBX statistics response format version. Docs list `2` as the new format and `1` as the old format. Default: `2`. |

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
      "status": "string",
      "version": 1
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
| `version` | number |  |

## Native endpoint

Through the native Novofon API, this operation is `GET /v1/statistics/pbx/` (base URL `https://api.novofon.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-pbx-call-statistics.md) for the provider-specific parameters and requirements.

