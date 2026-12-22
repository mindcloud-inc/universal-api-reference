# Next Cloud OCS: Search Sharees

Finds sharees in Next Cloud OCS.

```
POST https://connect.mindcloud.co/v2/universal/apps/nextCloudOCS/actions/search-sharees/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Next Cloud OCS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nextCloudOCS/actions/search-sharees/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "search": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nextCloudOCS/actions/search-sharees/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "search": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `search` | string | yes | Search term for sharee lookup. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "label": "string",
      "shareType": 1,
      "shareWith": "string",
      "value": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `label` | string |  |
| `shareType` | number |  |
| `shareWith` | string |  |
| `value` | object |  |

## Native endpoint

Through the native Next Cloud OCS API, this operation is `GET /ocs/v1.php/apps/files_sharing/api/v1/sharees` (base URL `https://demo2.nextcloud.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-sharees.md) for the provider-specific parameters and requirements.

