# zipBoard: Delete Review Link

Deletes an existing review link from zipBoard.

```
POST https://connect.mindcloud.co/v2/universal/apps/zipBoard/actions/delete-review-link/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a zipBoard `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zipBoard/actions/delete-review-link/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zipBoard/actions/delete-review-link/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Review link token ID to delete. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "expireDate": "string",
      "fileid": "string",
      "id": "string",
      "projectid": "string",
      "secure": true,
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `expireDate` | string | Review link expiration date. |
| `fileid` | string | File identifier. |
| `id` | string | Review link identifier. |
| `projectid` | string | Project identifier. |
| `secure` | boolean | Whether the link is secure. |
| `type` | string | Review link type. |

## Native endpoint

Through the native zipBoard API, this operation is `DELETE /shareurl/:id` (base URL `https://app.zipboard.co/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-review-link.md) for the provider-specific parameters and requirements.

