# Incontrol: Get Organization

Retrieves details for an organization from Incontrol.

```
POST https://connect.mindcloud.co/v2/universal/apps/incontrol/actions/get-organization/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Incontrol `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/incontrol/actions/get-organization/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/incontrol/actions/get-organization/run', {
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
| `id` | string | yes | The organization ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created": "2026-05-07T12:00:00.000Z",
      "expiredDate": "2026-05-07T12:00:00.000Z",
      "groups": [
        {}
      ],
      "id": "string",
      "name": "Ava Chen",
      "paymentPlan": "string",
      "rights": [
        "string"
      ],
      "updated": "2026-05-07T12:00:00.000Z",
      "userSlots": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created` | date | Creation timestamp. |
| `expiredDate` | date | Plan expiration timestamp. |
| `groups` | array<object> | Groups associated with the organization. |
| `id` | string | Organization ID. |
| `name` | string | Organization name. |
| `paymentPlan` | string | Payment plan name. |
| `rights` | array<string> | Organization rights available to the token. |
| `updated` | date | Last update timestamp. |
| `userSlots` | number | Number of user slots included in the plan. |

## Native endpoint

Through the native Incontrol API, this operation is `GET /api/v1/organization/{{id}}` (base URL `https://portal.incontrol.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-organization.md) for the provider-specific parameters and requirements.

