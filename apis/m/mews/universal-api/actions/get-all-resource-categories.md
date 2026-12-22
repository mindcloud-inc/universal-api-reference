# Mews: Get All Resource Categories

Retrieves resource categories from Mews.

```
POST https://connect.mindcloud.co/v2/universal/apps/mews/actions/get-all-resource-categories/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mews `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mews/actions/get-all-resource-categories/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mews/actions/get-all-resource-categories/run', {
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
| `serviceIds[]` | array<string> | yes | Service identifiers whose resource categories should be returned. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountingCategoryId": "string",
      "capacity": 1,
      "classification": "string",
      "descriptions": {},
      "enterpriseId": "string",
      "externalIdentifier": "string",
      "extraCapacity": 1,
      "id": "string",
      "isActive": true,
      "names": {},
      "ordering": 1,
      "serviceId": "string",
      "shortNames": {},
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountingCategoryId` | string | Linked accounting-category identifier when present. |
| `capacity` | number | Base capacity. |
| `classification` | string | Category classification when present. |
| `descriptions` | object | Localized descriptions. |
| `enterpriseId` | string | Enterprise identifier. |
| `externalIdentifier` | string | External identifier when present. |
| `extraCapacity` | number | Extra capacity. |
| `id` | string | Unique identifier of the resource category. |
| `isActive` | boolean | Whether the resource category is active. |
| `names` | object | Localized category names. |
| `ordering` | number | Ordering value. |
| `serviceId` | string | Service identifier. |
| `shortNames` | object | Localized short names. |
| `type` | string | Resource-category type. |

## Native endpoint

Through the native Mews API, this operation is `POST /resourceCategories/getAll` (base URL `{{credentials.platformAddress}}/api/connector/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-all-resource-categories.md) for the provider-specific parameters and requirements.

