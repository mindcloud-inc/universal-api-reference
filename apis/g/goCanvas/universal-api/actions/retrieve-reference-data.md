# GoCanvas: Retrieve Reference Data



```
POST https://connect.mindcloud.co/v2/universal/apps/goCanvas/actions/retrieve-reference-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GoCanvas `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goCanvas/actions/retrieve-reference-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "referenceDataId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goCanvas/actions/retrieve-reference-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "referenceDataId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `referenceDataId` | number | yes |  |
| `format` | list<string> | no | Use Rows with Index to retrieve the row identifiers needed for updates and deletions. One of: `rows`, `rows_with_index`. Default: `rows`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "departmentId": 1,
      "description": "string",
      "id": 1,
      "name": "Ava Chen",
      "type": "string",
      "useUserGroups": true,
      "version": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `departmentId` | number |  |
| `description` | string |  |
| `id` | number |  |
| `name` | string |  |
| `type` | string |  |
| `useUserGroups` | boolean |  |
| `version` | number |  |

## Native endpoint

Through the native GoCanvas API, this operation is `GET /reference_data/:referenceDataId` (base URL `https://www.gocanvas.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-reference-data.md) for the provider-specific parameters and requirements.

