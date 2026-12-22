# Quentn: Update Contact Comment



```
POST https://connect.mindcloud.co/v2/universal/apps/quentn/actions/update-contact-comment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Quentn `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quentn/actions/update-contact-comment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "contactId": "123",
    "commentId": "456",
    "comment": "Updated follow-up note"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/quentn/actions/update-contact-comment/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "contactId": "123",
      "commentId": "456",
      "comment": "Updated follow-up note"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `contactId` | number | yes | Numeric Quentn contact id. Example: `123`. |
| `commentId` | number | yes | Existing comment id to update. Example: `456`. |
| `comment` | string | yes | Replacement comment text. Example: `Updated follow-up note`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `success` | boolean | Whether Quentn accepted the comment update request. |

## Native endpoint

Through the native Quentn API, this operation is `PUT /contact/:contact_id/comments` (base URL `https://tbg6y3.us-1.quentn.com/public/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-contact-comment.md) for the provider-specific parameters and requirements.

