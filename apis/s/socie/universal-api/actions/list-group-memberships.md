# Socie: List Group Memberships



```
POST https://connect.mindcloud.co/v2/universal/apps/socie/actions/list-group-memberships/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Socie `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/socie/actions/list-group-memberships/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "groupIdentifier": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/socie/actions/list-group-memberships/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "groupIdentifier": "string"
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
| `groupIdentifier` | string | yes | The Socie id or externalId of the group. |
| `limit` | number | no | Maximum number of memberships to return. |
| `skip` | number | no | Number of memberships to skip before returning results. |
| `sort` | string | no | Sort fields in Socie format, for example orderNumber:asc. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "externalId": "string",
      "id": "string",
      "memberExternalId": "string",
      "memberId": "string",
      "orderNumber": 1,
      "role": "string",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `externalId` | string | The external id for the group membership. |
| `id` | string | The Socie group membership id. |
| `memberExternalId` | string | The external member id linked to the membership. |
| `memberId` | string | The Socie member id linked to the membership. |
| `orderNumber` | number | The display order for the group membership. |
| `role` | string | The role assigned in the group membership. |
| `title` | string | The title for the group membership. |

## Native endpoint

Through the native Socie API, this operation is `GET /api/v1/groups/:groupIdentifier/memberships` (base URL `https://api.socie.nl`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-group-memberships.md) for the provider-specific parameters and requirements.

