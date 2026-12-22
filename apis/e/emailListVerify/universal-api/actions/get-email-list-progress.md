# EmailListVerify: Get Email List Progress

Retrieves email list verification progress from EmailListVerify.

```
POST https://connect.mindcloud.co/v2/universal/apps/emailListVerify/actions/get-email-list-progress/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EmailListVerify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/emailListVerify/actions/get-email-list-progress/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/emailListVerify/actions/get-email-list-progress/run', {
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
| `id` | string | yes | Uploaded email list ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "credits": {
        "charged": 1,
        "returned": 1
      },
      "name": "Ava Chen",
      "progress": 1,
      "status": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date | Upload timestamp. |
| `credits` | object | Credit accounting for the email list. |
| `credits.charged` | number | Credits charged. |
| `credits.returned` | number | Credits returned. |
| `name` | string | Uploaded file name. |
| `progress` | number | Completion percentage. |
| `status` | string | Email list status. |
| `updatedAt` | date | Last update timestamp. |

## Native endpoint

Through the native EmailListVerify API, this operation is `GET /api/maillists/:id/progress` (base URL `https://api.emaillistverify.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-email-list-progress.md) for the provider-specific parameters and requirements.

