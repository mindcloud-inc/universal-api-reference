# HelpSpace: Get Channels Report

Retrieves a channels report from HelpSpace.

```
POST https://connect.mindcloud.co/v2/universal/apps/helpSpace/actions/get-channels-report/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HelpSpace `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/helpSpace/actions/get-channels-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/helpSpace/actions/get-channels-report/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "channelUsage": {},
      "closed": [
        1
      ],
      "labels": [
        "string"
      ],
      "metrics": [
        {}
      ],
      "opened": [
        1
      ],
      "tagUsage": {},
      "topCustomers": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `channelUsage` | object |  |
| `closed` | array<number> |  |
| `labels` | array<string> |  |
| `metrics` | array<object> |  |
| `opened` | array<number> |  |
| `tagUsage` | object |  |
| `topCustomers` | array<object> |  |

## Native endpoint

Through the native HelpSpace API, this operation is `POST /reports/channels` (base URL `https://api.helpspace.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-channels-report.md) for the provider-specific parameters and requirements.

