# Shuffler: List Child Organizations

Retrieves child organizations from Shuffler.

```
POST https://connect.mindcloud.co/v2/universal/apps/shuffler/actions/list-child-organizations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shuffler `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shuffler/actions/list-child-organizations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "parentOrgId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shuffler/actions/list-child-organizations/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "parentOrgId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `cursor` | string | no | Optional pagination cursor. |
| `parentOrgId` | string | yes | Parent Org Id path parameter. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "isPartner": true,
      "name": "Ava Chen",
      "regionUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `isPartner` | boolean |  |
| `name` | string |  |
| `regionUrl` | string |  |

## Native endpoint

Through the native Shuffler API, this operation is `GET /orgs/{parentOrgId}/suborgs` (base URL `https://shuffler.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-child-organizations.md) for the provider-specific parameters and requirements.

