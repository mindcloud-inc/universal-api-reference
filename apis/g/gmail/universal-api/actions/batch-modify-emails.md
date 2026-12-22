# Google Mail: Batch Modify Emails

Updates labels on multiple Gmail messages.

```
POST https://connect.mindcloud.co/v2/universal/apps/gmail/actions/batch-modify-emails/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Mail `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gmail/actions/batch-modify-emails/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ids[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gmail/actions/batch-modify-emails/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ids[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ids[]` | array<string> | yes | The IDs of the messages to modify. Gmail accepts at most 1,000 IDs per request. |
| `addLabelIds` | list<string> | no | A list of label IDs to add to the messages. Accepts multiple values as an array. |
| `removeLabelIds` | list<string> | no | A list of label IDs to remove from the messages. Accepts multiple values as an array. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "addLabelIds": [
        "string"
      ],
      "ids": [
        "string"
      ],
      "removeLabelIds": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `addLabelIds` | array<string> |  |
| `ids` | array<string> |  |
| `removeLabelIds` | array<string> |  |

## Native endpoint

Through the native Google Mail API, this operation is `POST /messages/batchModify` (base URL `https://gmail.googleapis.com/gmail/v1/users/:userId`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/batch-modify-emails.md) for the provider-specific parameters and requirements.

