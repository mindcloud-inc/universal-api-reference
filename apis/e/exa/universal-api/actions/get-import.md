# Exa: Get Import

Retrieves an import from Exa.

```
POST https://connect.mindcloud.co/v2/universal/apps/exa/actions/get-import/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Exa `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/exa/actions/get-import/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/exa/actions/get-import/run', {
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
| `id` | string | yes | Import identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "entity": {},
      "failedAt": "2026-05-07T12:00:00.000Z",
      "failedMessage": "string",
      "failedReason": "string",
      "format": "string",
      "id": "string",
      "metadata": {},
      "object": "string",
      "status": "string",
      "title": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number | Number of records in the import. |
| `createdAt` | date | Creation timestamp. |
| `entity` | object | Imported entity configuration. |
| `failedAt` | date | Import failure timestamp. |
| `failedMessage` | string | Human-readable failure message. |
| `failedReason` | string | Reason the import failed. |
| `format` | string | Import format. |
| `id` | string | Unique import identifier. |
| `metadata` | object | Custom metadata. |
| `object` | string | Returned object type. |
| `status` | string | Import status. |
| `title` | string | Import title. |
| `updatedAt` | date | Last update timestamp. |

## Native endpoint

Through the native Exa API, this operation is `GET /websets/v0/imports/:id` (base URL `https://api.exa.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-import.md) for the provider-specific parameters and requirements.

