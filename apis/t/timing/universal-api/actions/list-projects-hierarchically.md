# Timing: List Projects Hierarchically

Retrieves the complete project hierarchy from Timing.

```
POST https://connect.mindcloud.co/v2/universal/apps/timing/actions/list-projects-hierarchically/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Timing `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timing/actions/list-projects-hierarchically/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/timing/actions/list-projects-hierarchically/run', {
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
      "children": [
        {}
      ],
      "color": "string",
      "customFields": {},
      "defaultBillingStatus": "string",
      "isArchived": true,
      "notes": "string",
      "parent": {
        "self": "string"
      },
      "productivityScore": 1,
      "self": "string",
      "teamId": "string",
      "title": "string",
      "titleChain": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `children` | array<object> |  |
| `color` | string |  |
| `customFields` | object |  |
| `defaultBillingStatus` | string |  |
| `isArchived` | boolean |  |
| `notes` | string |  |
| `parent.self` | string |  |
| `productivityScore` | number |  |
| `self` | string |  |
| `teamId` | string |  |
| `title` | string |  |
| `titleChain` | array<string> |  |

## Native endpoint

Through the native Timing API, this operation is `GET /projects/hierarchy` (base URL `https://web.timingapp.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-projects-hierarchically.md) for the provider-specific parameters and requirements.

