# TeamUp: Get Calendar Configuration

Retrieves configuration for a TeamUp calendar.

```
POST https://connect.mindcloud.co/v2/universal/apps/teamUp/actions/get-calendar-configuration/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TeamUp `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/teamUp/actions/get-calendar-configuration/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/teamUp/actions/get-calendar-configuration/run', {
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
      "configuration": {
        "identity": {
          "title": "string"
        },
        "link": {
          "key": "https://example.com"
        },
        "subcalendars": [
          [
            {}
          ]
        ]
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `configuration` | object |  |
| `configuration.identity` | object |  |
| `configuration.identity.title` | string |  |
| `configuration.link` | object |  |
| `configuration.link.key` | string |  |
| `configuration.subcalendars[]` | array<object> |  |
| `configuration.subcalendars[].id` | number |  |
| `configuration.subcalendars[].name` | string |  |

## Native endpoint

Through the native TeamUp API, this operation is `GET /:calendarKeyOrId/configuration` (base URL `https://api.teamup.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-calendar-configuration.md) for the provider-specific parameters and requirements.

