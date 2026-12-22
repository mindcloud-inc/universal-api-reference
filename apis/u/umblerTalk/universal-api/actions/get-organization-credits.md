# Umbler Talk: Get Organization Credits

Retrieves organization conversation limits from Umbler Talk.

```
POST https://connect.mindcloud.co/v2/universal/apps/umblerTalk/actions/get-organization-credits/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Umbler Talk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/umblerTalk/actions/get-organization-credits/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/umblerTalk/actions/get-organization-credits/run', {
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
      "organization": {},
      "packages": [
        {}
      ],
      "remainingCredits": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `organization` | object |  |
| `packages` | array<object> |  |
| `remainingCredits` | number |  |

## Native endpoint

Through the native Umbler Talk API, this operation is `GET /v1/organizations/[:id]/credits/` (base URL `https://app-utalk.umbler.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-organization-credits.md) for the provider-specific parameters and requirements.

