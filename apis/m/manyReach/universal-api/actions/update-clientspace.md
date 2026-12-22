# ManyReach: Update Clientspace

Updates an existing clientspace in ManyReach.

```
POST https://connect.mindcloud.co/v2/universal/apps/manyReach/actions/update-clientspace/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ManyReach `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/manyReach/actions/update-clientspace/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/manyReach/actions/update-clientspace/run', {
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
| `autoAllocate` | boolean | no | Whether credits are allocated automatically. |
| `creditAmount` | number | no | Recurring credit amount for the clientspace. |
| `id` | string | yes | The ID of the clientspace to update. |
| `separateCredits` | boolean | no | Whether the clientspace uses a separate credit pool. |
| `title` | string | no | Clientspace display name. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "apiKey": "string",
      "autoAllocate": true,
      "clientspaceId": 1,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "creditAmount": 1,
      "separateCredits": true,
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `apiKey` | string |  |
| `autoAllocate` | boolean |  |
| `clientspaceId` | number |  |
| `createdAt` | date |  |
| `creditAmount` | number |  |
| `separateCredits` | boolean |  |
| `title` | string |  |

## Native endpoint

Through the native ManyReach API, this operation is `PATCH https://api.manyreach.com/api/v2/clientspaces/:id` (base URL `https://api.manyreach.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-clientspace.md) for the provider-specific parameters and requirements.

