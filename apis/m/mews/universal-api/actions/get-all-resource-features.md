# Mews: Get All Resource Features

Retrieves resource features from Mews.

```
POST https://connect.mindcloud.co/v2/universal/apps/mews/actions/get-all-resource-features/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mews `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mews/actions/get-all-resource-features/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "serviceIds[]": [
      "string"
    ]
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mews/actions/get-all-resource-features/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "serviceIds[]": ["string"]
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `serviceIds[]` | array<string> | yes | Service identifiers whose resource features should be returned. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "classification": "string",
      "createdUtc": "2026-05-07T12:00:00.000Z",
      "descriptions": {},
      "id": "string",
      "isActive": true,
      "names": {},
      "serviceId": "string",
      "shortNames": {},
      "updatedUtc": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `classification` | string | Resource-feature classification. |
| `createdUtc` | date | Creation timestamp in UTC. |
| `descriptions` | object | Localized descriptions. |
| `id` | string | Unique identifier of the resource feature. |
| `isActive` | boolean | Whether the resource feature is active. |
| `names` | object | Localized feature names. |
| `serviceId` | string | Service identifier. |
| `shortNames` | object | Localized short names. |
| `updatedUtc` | date | Last update timestamp in UTC. |

## Native endpoint

Through the native Mews API, this operation is `POST /resourceFeatures/getAll` (base URL `{{credentials.platformAddress}}/api/connector/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-all-resource-features.md) for the provider-specific parameters and requirements.

