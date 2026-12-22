# Umbler Talk: Get Organization Details

Retrieves organization details from Umbler Talk.

```
POST https://connect.mindcloud.co/v2/universal/apps/umblerTalk/actions/get-organization-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Umbler Talk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/umblerTalk/actions/get-organization-details/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/umblerTalk/actions/get-organization-details/run', {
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
      "city": "string",
      "cnpj": "string",
      "createdAtUTC": "2026-05-07T12:00:00.000Z",
      "financeEmail": "ava@example.com",
      "iconUrl": "https://example.com",
      "id": "string",
      "name": "Ava Chen",
      "phone": "string",
      "state": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `city` | string |  |
| `cnpj` | string |  |
| `createdAtUTC` | date |  |
| `financeEmail` | string |  |
| `iconUrl` | string |  |
| `id` | string |  |
| `name` | string |  |
| `phone` | string |  |
| `state` | string |  |

## Native endpoint

Through the native Umbler Talk API, this operation is `GET /v1/organizations/[:id]/details/` (base URL `https://app-utalk.umbler.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-organization-details.md) for the provider-specific parameters and requirements.

