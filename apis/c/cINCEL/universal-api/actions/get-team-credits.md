# CINCEL: Get Team Credits



```
POST https://connect.mindcloud.co/v2/universal/apps/cINCEL/actions/get-team-credits/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CINCEL `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cINCEL/actions/get-team-credits/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "team": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cINCEL/actions/get-team-credits/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "team": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `team` | string | yes | UUID of the team whose credits should be retrieved. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "docs": {},
      "gbgVerfications": {},
      "kyc": {},
      "timestamps": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `docs` | object | Document credit totals grouped by source and usage. |
| `gbgVerfications` | object | GBG verification credit totals when present. |
| `kyc` | object | KYC credit totals grouped by source and usage. |
| `timestamps` | object | Timestamp credit totals grouped by source and usage. |

## Native endpoint

Through the native CINCEL API, this operation is `GET /teams/:team/credits` (base URL `https://api.cincel.digital/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-team-credits.md) for the provider-specific parameters and requirements.

