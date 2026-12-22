# CoachAccountable: List Offering Collections

Retrieves offering collections from CoachAccountable.

```
POST https://connect.mindcloud.co/v2/universal/apps/coachAccountable/actions/list-offering-collections/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CoachAccountable `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coachAccountable/actions/list-offering-collections/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/coachAccountable/actions/list-offering-collections/run', {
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
      "ID": 1,
      "iframeURL": "https://example.com",
      "name": "Ava Chen",
      "OfferingSet": [
        {
          "blurb": "string",
          "CoachID": 1,
          "description": "string",
          "ID": 1,
          "name": "Ava Chen",
          "price": 1
        }
      ],
      "scriptURL": "https://example.com",
      "URL": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ID` | number |  |
| `iframeURL` | string |  |
| `name` | string |  |
| `OfferingSet` | array<object> |  |
| `OfferingSet[].blurb` | string |  |
| `OfferingSet[].CoachID` | number |  |
| `OfferingSet[].description` | string |  |
| `OfferingSet[].ID` | number |  |
| `OfferingSet[].name` | string |  |
| `OfferingSet[].price` | number |  |
| `scriptURL` | string |  |
| `URL` | string |  |

## Native endpoint

Through the native CoachAccountable API, this operation is `POST /` (base URL `https://www.coachaccountable.com/API`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-offering-collections.md) for the provider-specific parameters and requirements.

