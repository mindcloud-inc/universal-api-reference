# Reteach: List Participations



```
POST https://connect.mindcloud.co/v2/universal/apps/reteach/actions/list-participations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Reteach `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/reteach/actions/list-participations/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/reteach/actions/list-participations/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customerIdentifier` | string | no | Filter by the customer id, email, username, or externalId. |
| `courseId` | string | no | Filter by the id of the course. |
| `customerCertificateId` | string | no | Filter by the id of the customer certificate. |
| `externalId` | string | no | Filter participations by externalId. |
| `hasExternalId` | boolean | no | Filter for participations with or without externalId. |
| `status` | string | no | Filter by participation status. Multiple values can be comma-separated. Accepts multiple values as an array. |
| `completedAtSince` | string | no | Filter for completed participations since a specific date. |
| `hasCertificate` | boolean | no | Filter for participations with or without certificate. |
| `isExpired` | boolean | no | Filter for expired or non-expired participations. |
| `isRequired` | boolean | no | Filter for required or non-required participations. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "resultCount": 1,
      "results": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `resultCount` | number | The total number of matching participations. |
| `results` | array<object> | The current page of participations. |

## Native endpoint

Through the native Reteach API, this operation is `GET /participation` (base URL `https://api.reteach.io`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-participations.md) for the provider-specific parameters and requirements.

