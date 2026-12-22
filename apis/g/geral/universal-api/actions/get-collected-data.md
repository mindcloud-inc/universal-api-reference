# Geral: Get Collected Data

Retrieves collected data from Geral by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/geral/actions/get-collected-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Geral `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/geral/actions/get-collected-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "datumId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/geral/actions/get-collected-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "datumId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `datumId` | number | yes | The collected data record ID to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "biolink_block_id": 1,
      "data": {},
      "datetime": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "link_id": 1,
      "project_id": 1,
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `biolink_block_id` | number | Biolink block ID. |
| `data` | object | Collected data payload. |
| `datetime` | date | Creation timestamp. |
| `id` | number | Collected data ID. |
| `link_id` | number | Link ID. |
| `project_id` | number | Project ID. |
| `type` | string | Collected data type. |

## Native endpoint

Through the native Geral API, this operation is `GET /data/:datum_id` (base URL `https://ger.al/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-collected-data.md) for the provider-specific parameters and requirements.

