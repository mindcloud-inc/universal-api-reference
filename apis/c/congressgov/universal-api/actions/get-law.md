# Congress.gov: Get Law

Retrieves a law from Congress.gov.

```
POST https://connect.mindcloud.co/v2/universal/apps/congressgov/actions/get-law/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Congress.gov `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/congressgov/actions/get-law/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "congress": "118",
    "lawType": "pub",
    "lawNumber": "1"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/congressgov/actions/get-law/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "congress": "118",
      "lawType": "pub",
      "lawNumber": "1"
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
| `lawType` | string | yes | The law type. Values are pub or priv. Example: `pub`. |
| `lawNumber` | number | yes | The law number. Example: `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bill": {},
      "request": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bill` | object |  |
| `request` | object |  |

## Native endpoint

Through the native Congress.gov API, this operation is `GET /law/:congress/:lawType/:lawNumber` (base URL `https://api.congress.gov/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-law.md) for the provider-specific parameters and requirements.

