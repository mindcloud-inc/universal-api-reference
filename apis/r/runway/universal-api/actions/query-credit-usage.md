# Runway: Query Credit Usage

Retrieves organization credit usage from Runway.

```
POST https://connect.mindcloud.co/v2/universal/apps/runway/actions/query-credit-usage/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Runway `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/runway/actions/query-credit-usage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/runway/actions/query-credit-usage/run', {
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
| `beforeDate` | string | no | UTC exclusive end date in YYYY-MM-DD format. Defaults to tomorrow if omitted. |
| `startDate` | string | no | UTC start date in YYYY-MM-DD format for usage aggregation. Defaults to 30 days ago if omitted. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "models": [
        "string"
      ],
      "results": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `models` | array<string> |  |
| `results` | array<object> |  |

## Native endpoint

Through the native Runway API, this operation is `POST /v1/organization/usage` (base URL `https://api.dev.runwayml.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/query-credit-usage.md) for the provider-specific parameters and requirements.

