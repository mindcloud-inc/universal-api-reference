# DataBridge: Upsert Document Summary

Creates or updates a document summary in DataBridge.

```
POST https://connect.mindcloud.co/v2/universal/apps/dataBridge/actions/upsert-document-summary/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DataBridge `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dataBridge/actions/upsert-document-summary/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dataBridge/actions/upsert-document-summary/run', {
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
      "bucket": {},
      "content": "string",
      "storageKey": "string",
      "updatedAt": {},
      "version": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bucket` | object |  |
| `content` | string |  |
| `storageKey` | string |  |
| `updatedAt` | object |  |
| `version` | number |  |

## Native endpoint

Through the native DataBridge API, this operation is `PUT /documents/:document_id/summary` (base URL `https://api.morphik.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/upsert-document-summary.md) for the provider-specific parameters and requirements.

