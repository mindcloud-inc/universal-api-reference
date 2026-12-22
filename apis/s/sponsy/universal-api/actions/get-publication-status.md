# Sponsy: Get Publication Status

Retrieves a publication status from Sponsy.

```
POST https://connect.mindcloud.co/v2/universal/apps/sponsy/actions/get-publication-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sponsy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sponsy/actions/get-publication-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "publicationId": "string",
    "statusId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sponsy/actions/get-publication-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "publicationId": "string",
      "statusId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `publicationId` | list<string> | yes | Publication ID from List Publications. |
| `statusId` | string | yes | Status ID from List Publication Statuses. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "color": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "deletedAt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "name": "Ava Chen",
      "order": 1,
      "shapeCode": "string",
      "slug": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `color` | string | Status color. |
| `createdAt` | date | Status creation timestamp. |
| `deletedAt` | date | Deletion timestamp when present. |
| `id` | string | Sponsy status ID. |
| `name` | string | Status name. |
| `order` | number | Status display order. |
| `shapeCode` | string | Status shape code. |
| `slug` | string | Status slug. |
| `updatedAt` | date | Status update timestamp. |

## Native endpoint

Through the native Sponsy API, this operation is `GET /v1/publications/:publicationId/status/:statusId` (base URL `https://api.getsponsy.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-publication-status.md) for the provider-specific parameters and requirements.

