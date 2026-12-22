# Smarty-streets: Validate US Street Address

Retrieves validated US street addresses from Smarty-streets.

```
POST https://connect.mindcloud.co/v2/universal/apps/smartyStreets/actions/validate-us-street-address/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Smarty-streets `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartyStreets/actions/validate-us-street-address/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "street": "1 Santa Claus Ln",
    "city": "North Pole",
    "state": "AK"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smartyStreets/actions/validate-us-street-address/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "street": "1 Santa Claus Ln",
      "city": "North Pole",
      "state": "AK"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `street` | string | yes | Street line of the address. Default: `1 Santa Claus Ln`. |
| `city` | string | yes | City name for the address. Default: `North Pole`. |
| `state` | string | yes | State name or abbreviation. Default: `AK`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "analysis": {},
      "candidateIndex": 1,
      "components": {},
      "deliveryLine1": "string",
      "inputIndex": 1,
      "lastLine": "string",
      "metadata": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `analysis` | object |  |
| `candidateIndex` | number |  |
| `components` | object |  |
| `deliveryLine1` | string |  |
| `inputIndex` | number |  |
| `lastLine` | string |  |
| `metadata` | object |  |

## Native endpoint

Through the native Smarty-streets API, this operation is `GET /street-address` (base URL `https://us-street.api.smarty.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/validate-us-street-address.md) for the provider-specific parameters and requirements.

