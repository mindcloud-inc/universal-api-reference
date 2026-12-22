# Tableau Cloud: Update Data Source Connections

Updates data source connections in Tableau Cloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/tableauCloud/actions/update-data-source-connections/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tableau Cloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tableauCloud/actions/update-data-source-connections/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tableauCloud/actions/update-data-source-connections/run', {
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
      "authenticationType": "string",
      "embedPassword": "string",
      "id": "string",
      "queryTaggingEnabled": "string",
      "serverAddress": "string",
      "serverPort": "string",
      "type": "string",
      "userName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `authenticationType` | string | Authentication type. |
| `embedPassword` | string | Whether the password is embedded. |
| `id` | string | Connection ID. |
| `queryTaggingEnabled` | string | Whether query tagging is enabled. |
| `serverAddress` | string | Server address. |
| `serverPort` | string | Server port. |
| `type` | string | Connection type. |
| `userName` | string | User name. |

## Native endpoint

Through the native Tableau Cloud API, this operation is `PUT /sites/site-id/datasources/datasource-id/connections` (base URL `https://us-east-1.online.tableau.com/api/3.28`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-data-source-connections.md) for the provider-specific parameters and requirements.

