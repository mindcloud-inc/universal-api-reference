# Mews: Get All Tax Environments

Retrieves tax environments from Mews.

```
POST https://connect.mindcloud.co/v2/universal/apps/mews/actions/get-all-tax-environments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mews `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mews/actions/get-all-tax-environments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mews/actions/get-all-tax-environments/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "code": "string",
      "countryCode": "string",
      "taxationCodes": [
        "string"
      ],
      "validityEndUtc": "2026-05-07T12:00:00.000Z",
      "validityStartUtc": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | string | Tax-environment code. |
| `countryCode` | string | Country code for the tax environment. |
| `taxationCodes` | array<string> | Taxation codes included in the environment. |
| `validityEndUtc` | date | Validity end timestamp in UTC when present. |
| `validityStartUtc` | date | Validity start timestamp in UTC when present. |

## Native endpoint

Through the native Mews API, this operation is `POST /taxEnvironments/getAll` (base URL `{{credentials.platformAddress}}/api/connector/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-all-tax-environments.md) for the provider-specific parameters and requirements.

