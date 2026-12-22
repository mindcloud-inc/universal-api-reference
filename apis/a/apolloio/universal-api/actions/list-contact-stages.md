# Apollo: List Contact Stages

Retrieves available contact stages from Apollo.

```
POST https://connect.mindcloud.co/v2/universal/apps/apolloio/actions/list-contact-stages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Apollo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/apolloio/actions/list-contact-stages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/apolloio/actions/list-contact-stages/run', {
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
      "category": "string",
      "displayName": "Ava Chen",
      "displayOrder": 1,
      "id": "string",
      "ignoreTriggerOverride": {},
      "isMeetingSet": {},
      "name": "Ava Chen",
      "teamId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `category` | string |  |
| `displayName` | string |  |
| `displayOrder` | number |  |
| `id` | string |  |
| `ignoreTriggerOverride` | object |  |
| `isMeetingSet` | object |  |
| `name` | string |  |
| `teamId` | string |  |

## Native endpoint

Through the native Apollo API, this operation is `GET v1/contact_stages` (base URL `https://app.apollo.io/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-contact-stages.md) for the provider-specific parameters and requirements.

