# Piloterr: List Crunchbase Funding Rounds



```
POST https://connect.mindcloud.co/v2/universal/apps/piloterr/actions/list-crunchbase-funding-rounds/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Piloterr `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/piloterr/actions/list-crunchbase-funding-rounds/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/piloterr/actions/list-crunchbase-funding-rounds/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `daysSinceAnnouncement` | string | no | Limit rounds announced within the last N days. |
| `fundedOrganizationIdentifier` | string | no | Crunchbase organization UUID to filter rounds. |
| `investmentType` | string | no | Crunchbase funding round type filter. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "results": {
        "identifier": {
          "value": "string"
        },
        "investmentType": "string"
      },
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `results.identifier.value` | string |  |
| `results.investmentType` | string |  |
| `total` | number |  |

## Native endpoint

Through the native Piloterr API, this operation is `GET /crunchbase/funding_rounds` (base URL `https://api.piloterr.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-crunchbase-funding-rounds.md) for the provider-specific parameters and requirements.

