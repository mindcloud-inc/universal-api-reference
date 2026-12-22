# HoorayHR: Get Contract

Retrieves an employment contract from HoorayHR.

```
POST https://connect.mindcloud.co/v2/universal/apps/hoorayHR/actions/get-contract/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HoorayHR `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hoorayHR/actions/get-contract/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hoorayHR/actions/get-contract/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | The contract ID to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contractEndDate": "string",
      "contractStartDate": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "labels": [
        {}
      ],
      "probationEndDate": "2026-05-07T12:00:00.000Z",
      "signedContract": 1,
      "status": "string",
      "type": 1,
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "userId": 1,
      "userIdApproved": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contractEndDate` | string |  |
| `contractStartDate` | string |  |
| `createdAt` | date |  |
| `id` | number |  |
| `labels` | array<object> |  |
| `probationEndDate` | date |  |
| `signedContract` | number |  |
| `status` | string |  |
| `type` | number |  |
| `updatedAt` | date |  |
| `userId` | number |  |
| `userIdApproved` | number |  |

## Native endpoint

Through the native HoorayHR API, this operation is `GET /contracts/:id` (base URL `https://api.hoorayhr.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-contract.md) for the provider-specific parameters and requirements.

