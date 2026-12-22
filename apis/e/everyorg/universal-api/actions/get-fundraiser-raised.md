# Every.org: Get Fundraiser Raised

Retrieves raised totals for a fundraiser from Every.org.

```
POST https://connect.mindcloud.co/v2/universal/apps/everyorg/actions/get-fundraiser-raised/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Every.org `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/everyorg/actions/get-fundraiser-raised/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "nonprofitIdentifier": "string",
    "fundraiserIdentifier": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/everyorg/actions/get-fundraiser-raised/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "nonprofitIdentifier": "string",
      "fundraiserIdentifier": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `nonprofitIdentifier` | string | yes | A nonprofit slug, EIN, nonprofit ID, or special-fundraiser for multi-nonprofit fundraisers. |
| `fundraiserIdentifier` | string | yes | Fundraiser slug or identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "currency": "string",
      "goalAmount": "string",
      "goalType": "string",
      "raised": "string",
      "supporters": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `currency` | string |  |
| `goalAmount` | string |  |
| `goalType` | string |  |
| `raised` | string |  |
| `supporters` | number |  |

## Native endpoint

Through the native Every.org API, this operation is `GET /nonprofit/:nonprofitIdentifier/fundraiser/:fundraiserIdentifier/raised` (base URL `https://partners.every.org/v0.2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-fundraiser-raised.md) for the provider-specific parameters and requirements.

