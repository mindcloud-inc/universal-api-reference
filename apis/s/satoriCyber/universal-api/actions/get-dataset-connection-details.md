# Satori Cyber: Get Dataset Connection Details

Retrieves dataset connection details from Satori Cyber.

```
POST https://connect.mindcloud.co/v2/universal/apps/satoriCyber/actions/get-dataset-connection-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Satori Cyber `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/satoriCyber/actions/get-dataset-connection-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "datasetId": "ds_12345"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/satoriCyber/actions/get-dataset-connection-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "datasetId": "ds_12345"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `datasetId` | string | yes | Dataset identifier. Example: `ds_12345`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "dataStores": [
        {}
      ],
      "description": "string",
      "excludeLocations": [
        {}
      ],
      "id": "string",
      "includeLocations": [
        {}
      ],
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dataStores` | array<object> |  |
| `description` | string |  |
| `excludeLocations` | array<object> |  |
| `id` | string |  |
| `includeLocations` | array<object> |  |
| `name` | string |  |

## Native endpoint

Through the native Satori Cyber API, this operation is `GET /api/v1/dataset/:datasetId/connection-details` (base URL `https://app.satoricyber.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-dataset-connection-details.md) for the provider-specific parameters and requirements.

