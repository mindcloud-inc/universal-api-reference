# Congress.gov: Get Committee Print

Retrieves a committee print from Congress.gov.

```
POST https://connect.mindcloud.co/v2/universal/apps/congressgov/actions/get-committee-print/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Congress.gov `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/congressgov/actions/get-committee-print/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "congress": "118",
    "chamber": "house",
    "jacketNumber": "48144"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/congressgov/actions/get-committee-print/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "congress": "118",
      "chamber": "house",
      "jacketNumber": "48144"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `congress` | number | yes | The congress number. For example, 118. Example: `118`. |
| `chamber` | string | yes | The chamber name. Values include house, senate, or joint. Example: `house`. |
| `jacketNumber` | number | yes | The jacket number for the print. For example, 48144. Example: `48144`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "committeePrint": {},
      "request": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `committeePrint` | object |  |
| `request` | object |  |

## Native endpoint

Through the native Congress.gov API, this operation is `GET /committee-print/:congress/:chamber/:jacketNumber` (base URL `https://api.congress.gov/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-committee-print.md) for the provider-specific parameters and requirements.

