# Zoominfo: Get Corporate Hierarchy Enrich Inputs

Retrieves corporate hierarchy enrich input fields from ZoomInfo.

```
POST https://connect.mindcloud.co/v2/universal/apps/zoominfo/actions/get-corporate-hierarchy-enrich-inputs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoominfo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zoominfo/actions/get-corporate-hierarchy-enrich-inputs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zoominfo/actions/get-corporate-hierarchy-enrich-inputs/run', {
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
      "accessGranted": "string",
      "description": "string",
      "fieldName": "Ava Chen",
      "fieldType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accessGranted` | string |  |
| `description` | string |  |
| `fieldName` | string |  |
| `fieldType` | string |  |

## Native endpoint

Through the native Zoominfo API, this operation is `GET lookup/inputfields/corporatehierarchy/enrich` (base URL `https://api.zoominfo.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-corporate-hierarchy-enrich-inputs.md) for the provider-specific parameters and requirements.

