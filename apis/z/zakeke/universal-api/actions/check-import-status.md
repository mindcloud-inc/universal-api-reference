# Zakeke: Check Import Status



```
POST https://connect.mindcloud.co/v2/universal/apps/zakeke/actions/check-import-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zakeke `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zakeke/actions/check-import-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "taskID": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zakeke/actions/check-import-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "taskID": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `taskID` | number | yes | Task identifier returned by Import Products Via CSV. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "errorOccurred": true,
      "importedProducts": [
        {
          "hasConfiguredArea": true,
          "productID": "string"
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
| `errorOccurred` | boolean |  |
| `importedProducts[].hasConfiguredArea` | boolean |  |
| `importedProducts[].productID` | string |  |

## Native endpoint

Through the native Zakeke API, this operation is `GET /v2/csv/importingresult/:taskID` (base URL `https://api.zakeke.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/check-import-status.md) for the provider-specific parameters and requirements.

