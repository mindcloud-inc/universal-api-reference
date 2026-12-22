# Hireflix: List Position Shareable Links

Retrieves shareable links for a position in Hireflix.

```
POST https://connect.mindcloud.co/v2/universal/apps/hireflix/actions/list-position-shareable-links/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hireflix `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hireflix/actions/list-position-shareable-links/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "variables.id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hireflix/actions/list-position-shareable-links/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "variables.id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `variables.id` | string | yes | The Hireflix position ID. |
| `variables.shareableLinkId` | string | no | Optionally limit the response to a specific position shareable link ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "allowEvaluation": true,
      "companyId": "string",
      "createdAt": 1,
      "displayFunnelInformation": true,
      "dynamic": true,
      "expires": 1,
      "id": "string",
      "labels": [
        "string"
      ],
      "name": "Ava Chen",
      "owner": "string",
      "positionId": "string",
      "updatedAt": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `allowEvaluation` | boolean |  |
| `companyId` | string |  |
| `createdAt` | number |  |
| `displayFunnelInformation` | boolean |  |
| `dynamic` | boolean |  |
| `expires` | number |  |
| `id` | string |  |
| `labels` | array<string> |  |
| `name` | string |  |
| `owner` | string |  |
| `positionId` | string |  |
| `updatedAt` | number |  |

## Native endpoint

Through the native Hireflix API, this operation is `POST me` (base URL `https://api.hireflix.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-position-shareable-links.md) for the provider-specific parameters and requirements.

