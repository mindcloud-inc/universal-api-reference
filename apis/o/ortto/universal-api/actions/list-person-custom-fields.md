# Ortto: List Person Custom Fields



```
POST https://connect.mindcloud.co/v2/universal/apps/ortto/actions/list-person-custom-fields/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ortto `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ortto/actions/list-person-custom-fields/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ortto/actions/list-person-custom-fields/run', {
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
      "fields": [
        {
          "field": {
            "displayType": "string",
            "id": "string",
            "liquidName": "Ava Chen",
            "name": "Ava Chen"
          },
          "trackedValue": true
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
| `fields[].field.displayType` | string |  |
| `fields[].field.id` | string |  |
| `fields[].field.liquidName` | string |  |
| `fields[].field.name` | string |  |
| `fields[].trackedValue` | boolean |  |

## Native endpoint

Through the native Ortto API, this operation is `POST /person/custom-field/get` (base URL `{{credentials.apiBaseUrl}}/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-person-custom-fields.md) for the provider-specific parameters and requirements.

