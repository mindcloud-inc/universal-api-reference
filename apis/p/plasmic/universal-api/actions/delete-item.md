# Plasmic: Delete Item

Deletes an item from Plasmic CMS.

```
POST https://connect.mindcloud.co/v2/universal/apps/plasmic/actions/delete-item/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Plasmic `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/plasmic/actions/delete-item/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "rowId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/plasmic/actions/delete-item/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "rowId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `rowId` | string | yes | The Plasmic row identifier to delete. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "deleted": true,
      "rowId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `deleted` | boolean | Whether the row delete completed successfully. |
| `rowId` | string | The deleted Plasmic CMS row ID from the request. |

## Native endpoint

Through the native Plasmic API, this operation is `DELETE /rows/:rowId` (base URL `https://data.plasmic.app/api/v1/cms`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-item.md) for the provider-specific parameters and requirements.

