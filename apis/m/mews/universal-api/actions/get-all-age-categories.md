# Mews: Get All Age Categories

Retrieves age categories from Mews.

```
POST https://connect.mindcloud.co/v2/universal/apps/mews/actions/get-all-age-categories/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mews `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mews/actions/get-all-age-categories/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mews/actions/get-all-age-categories/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "classification": "string",
      "createdUtc": "2026-05-07T12:00:00.000Z",
      "externalIdentifier": "string",
      "id": "string",
      "isActive": true,
      "maximalAge": 1,
      "minimalAge": 1,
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
| `classification` | string | Age-category classification. |
| `createdUtc` | date | Creation timestamp in UTC. |
| `externalIdentifier` | string | External identifier when present. |
| `id` | string | Unique identifier of the age category. |
| `isActive` | boolean | Whether the age category is active. |
| `maximalAge` | number | Maximum age included in the category. |
| `minimalAge` | number | Minimum age included in the category. |
| `names` | object | Localized age-category names. |
| `serviceId` | string | Service identifier. |
| `shortNames` | object | Localized short names. |
| `updatedUtc` | date | Last update timestamp in UTC. |

## Native endpoint

Through the native Mews API, this operation is `POST /ageCategories/getAll` (base URL `{{credentials.platformAddress}}/api/connector/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-all-age-categories.md) for the provider-specific parameters and requirements.

