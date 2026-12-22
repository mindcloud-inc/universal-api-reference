# Global Patron: Delete Datalist Entry Item

Deletes a datalist entry item from Global Patron.

```
POST https://connect.mindcloud.co/v2/universal/apps/globalPatron/actions/delete-datalist-entry-item/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Global Patron `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/globalPatron/actions/delete-datalist-entry-item/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "datalistId": "string",
    "datalistEntryId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/globalPatron/actions/delete-datalist-entry-item/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "datalistId": "string",
      "datalistEntryId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `datalistId` | string | yes | ID of the datalist. |
| `datalistEntryId` | string | yes | ID of the datalist entry item to delete. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "datalistEntryDeleted": true,
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `datalistEntryDeleted` | boolean | Whether the datalist entry item was deleted. |
| `message` | string | Provider status message. |

## Native endpoint

Through the native Global Patron API, this operation is `DELETE /api/restricted/datalist/{datalistId}/entry/{datalistEntryId}` (base URL `https://api.globalpatron.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-datalist-entry-item.md) for the provider-specific parameters and requirements.

