# SingleStore: Get Destination Database Details

Retrieves destination database details from SingleStore.

```
POST https://connect.mindcloud.co/v2/universal/apps/singleStore/actions/get-destination-database-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SingleStore `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/singleStore/actions/get-destination-database-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/singleStore/actions/get-destination-database-details/run', {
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
      "name": "Ava Chen",
      "value": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `name` | string | Connection field name returned by the API. |
| `value` | string | Connection field value returned by the API. |

## Native endpoint

Through the native SingleStore API, this operation is `GET /conn-dst` (base URL `https://{{credentials.flowEndpoint}}:30081/ingest/api/ingest`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-destination-database-details.md) for the provider-specific parameters and requirements.

