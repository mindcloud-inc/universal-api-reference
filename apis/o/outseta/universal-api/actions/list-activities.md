# Outseta: List Activities

Retrieves a list of activities from Outseta.

```
POST https://connect.mindcloud.co/v2/universal/apps/outseta/actions/list-activities/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Outseta `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/outseta/actions/list-activities/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/outseta/actions/list-activities/run', {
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
| `activityType` | number | no |  |
| `entityType` | number | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ActivityData": "string",
      "ActivityDateTime": "string",
      "ActivityType": 1,
      "Created": "string",
      "Description": "string",
      "EntityType": 1,
      "EntityUid": "string",
      "Title": "string",
      "Uid": "string",
      "Updated": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ActivityData` | string |  |
| `ActivityDateTime` | string |  |
| `ActivityType` | number |  |
| `Created` | string |  |
| `Description` | string |  |
| `EntityType` | number |  |
| `EntityUid` | string |  |
| `Title` | string |  |
| `Uid` | string |  |
| `Updated` | string |  |

## Native endpoint

Through the native Outseta API, this operation is `GET /activities` (base URL `https://{{credentials.subdomain}}.outseta.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-activities.md) for the provider-specific parameters and requirements.

