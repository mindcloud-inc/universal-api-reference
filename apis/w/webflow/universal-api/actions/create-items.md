# Webflow: Create Items

Creates staged collection items in Webflow.

```
POST https://connect.mindcloud.co/v2/universal/apps/webflow/actions/create-items/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Webflow `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webflow/actions/create-items/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "collectionId": "string",
    "items": {},
    "items[].fieldData": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/webflow/actions/create-items/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "collectionId": "string",
      "items": {},
      "items[].fieldData": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `collectionId` | string | yes | The unique identifier of the collection. |
| `items` | list<object> | yes | List of collection items to create. |
| `items[].fieldData` | object | yes | Field data payload for each item. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `isArchived` | boolean | no | Set created items as archived. |
| `isDraft` | boolean | no | Set created items as draft. |
| `cmsLocaleIds` | list<string> | no | Locales to apply when creating localized items. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "items": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `items` | array<object> | Created collection items. |

## Native endpoint

Through the native Webflow API, this operation is `POST /collections/:collection_id/items` (base URL `https://api.webflow.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-items.md) for the provider-specific parameters and requirements.

