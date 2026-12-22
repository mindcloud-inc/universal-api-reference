# RICOH360 Tours: Get Team By API Key



```
POST https://connect.mindcloud.co/v2/universal/apps/rICOH360Tours/actions/get-team-by-api-key/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RICOH360 Tours `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rICOH360Tours/actions/get-team-by-api-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rICOH360Tours/actions/get-team-by-api-key/run', {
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
      "data": {
        "Type": {
          "fields": [
            {
              "name": "Ava Chen",
              "type": {
                "kind": "string",
                "name": "Ava Chen",
                "ofType": {}
              }
            }
          ]
        }
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.Type.fields[].name` | string |  |
| `data.Type.fields[].type.kind` | string |  |
| `data.Type.fields[].type.name` | string |  |
| `data.Type.fields[].type.ofType` | object |  |

## Native endpoint

Through the native RICOH360 Tours API, this operation is `POST /graphql` (base URL `https://bbomwcm27nhalfwjvwzy6qbrim.appsync-api.us-west-2.amazonaws.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-team-by-api-key.md) for the provider-specific parameters and requirements.

