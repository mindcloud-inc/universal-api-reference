# Quantcast: List Members

Retrieves organization members from Quantcast.

```
POST https://connect.mindcloud.co/v2/universal/apps/quantcast/actions/list-members/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Quantcast `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quantcast/actions/list-members/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizationId": "88297"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/quantcast/actions/list-members/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organizationId": "88297"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `organizationId` | number | yes | Quantcast organization identifier required to list members. Default: `88297`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "members": {
        "edges": {
          "userEmail": "ava@example.com",
          "userId": "string"
        }
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `members` | object | Members connection returned by Quantcast. |
| `members.edges` | array<object> | Member nodes in the result set. |
| `members.edges.userEmail` | string | Member email address. |
| `members.edges.userId` | string | Quantcast user identifier. |

## Native endpoint

Through the native Quantcast API, this operation is `GET /api/v2/graphql` (base URL `https://developers.quantcast.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-members.md) for the provider-specific parameters and requirements.

