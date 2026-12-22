# Swarm: Fetch Companies

Retrieves companies from Swarm by company ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/swarm/actions/fetch-companies/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Swarm `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/swarm/actions/fetch-companies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ids[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/swarm/actions/fetch-companies/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ids[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fields[]` | array<string> | no | Optional response fields such as company_info or tags. Provide a JSON array when needed. Accepts multiple values as an array. |
| `ids[]` | array<string> | yes | One or more Swarm company IDs to fetch. Provide a JSON array of IDs or add values in the UI. Accepts multiple values as an array. |

## Response

```json
{
  "success": true,
  "data": [
    {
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
| `results` | array<object> | Fetched company records keyed by requested fields. |

## Native endpoint

Through the native Swarm API, this operation is `POST /companies/fetch` (base URL `https://bee.theswarm.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/fetch-companies.md) for the provider-specific parameters and requirements.

