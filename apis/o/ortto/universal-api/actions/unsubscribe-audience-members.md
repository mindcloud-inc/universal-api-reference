# Ortto: Unsubscribe Audience Members



```
POST https://connect.mindcloud.co/v2/universal/apps/ortto/actions/unsubscribe-audience-members/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ortto `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ortto/actions/unsubscribe-audience-members/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "audienceId": "string",
    "people[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ortto/actions/unsubscribe-audience-members/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "audienceId": "string",
      "people[]": [{}]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `audienceId` | string | yes | Audience to unsubscribe people from. |
| `people[]` | array<object> | yes | Audience member updates. |
| `async` | boolean | no | Queue the subscription update asynchronously. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "audienceId": "string",
      "people": [
        {
          "personStatus": "string",
          "status": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `audienceId` | string |  |
| `people[].personStatus` | string |  |
| `people[].status` | string |  |

## Native endpoint

Through the native Ortto API, this operation is `PUT /audience/subscribe` (base URL `{{credentials.apiBaseUrl}}/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/unsubscribe-audience-members.md) for the provider-specific parameters and requirements.

