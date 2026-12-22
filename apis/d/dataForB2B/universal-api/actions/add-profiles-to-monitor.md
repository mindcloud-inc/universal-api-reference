# DataForB2B: Add Profiles To Monitor

Adds profiles to monitoring in DataForB2B.

```
POST https://connect.mindcloud.co/v2/universal/apps/dataForB2B/actions/add-profiles-to-monitor/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DataForB2B `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dataForB2B/actions/add-profiles-to-monitor/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "profileIds": [
      "https://www.linkedin.com/in/satyanadella/"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dataForB2B/actions/add-profiles-to-monitor/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "profileIds": ["https://www.linkedin.com/in/satyanadella/"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `profileIds` | object<string> | yes | Profile URLs or profile IDs to start monitoring. Default: `["https://www.linkedin.com/in/satyanadella/"]`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "added": 1,
      "already_monitored": 1,
      "errors": [
        {}
      ],
      "failed": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `added` | number |  |
| `already_monitored` | number |  |
| `errors` | array<object> |  |
| `failed` | number |  |

## Native endpoint

Through the native DataForB2B API, this operation is `POST /webhooks/profiles` (base URL `https://api.dataforb2b.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/add-profiles-to-monitor.md) for the provider-specific parameters and requirements.

