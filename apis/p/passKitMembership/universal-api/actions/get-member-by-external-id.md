# PassKit Membership: Get Member By External ID

Retrieves a member from PassKit Membership by external ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/passKitMembership/actions/get-member-by-external-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PassKit Membership `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/passKitMembership/actions/get-member-by-external-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "externalId": "string",
    "programId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/passKitMembership/actions/get-member-by-external-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "externalId": "string",
      "programId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `externalId` | string | yes | Member external id. |
| `programId` | string | yes | PassKit membership program id. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created": "string",
      "externalId": "string",
      "id": "string",
      "optOut": true,
      "points": 1,
      "profileImage": "string",
      "programId": "string",
      "secondaryPoints": 1,
      "status": "string",
      "tierId": "string",
      "tierPoints": 1,
      "updated": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created` | string |  |
| `externalId` | string |  |
| `id` | string |  |
| `optOut` | boolean |  |
| `points` | number |  |
| `profileImage` | string |  |
| `programId` | string |  |
| `secondaryPoints` | number |  |
| `status` | string |  |
| `tierId` | string |  |
| `tierPoints` | number |  |
| `updated` | string |  |

## Native endpoint

Through the native PassKit Membership API, this operation is `GET /members/member/externalId/:programId/:externalId` (base URL `https://api.pub2.passkit.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-member-by-external-id.md) for the provider-specific parameters and requirements.

