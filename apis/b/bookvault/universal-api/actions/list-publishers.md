# Bookvault: List Publishers

Retrieves publishers from your Bookvault account.

```
POST https://connect.mindcloud.co/v2/universal/apps/bookvault/actions/list-publishers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bookvault `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bookvault/actions/list-publishers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bookvault/actions/list-publishers/run', {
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
      "CityOfPublication": "string",
      "CountryOfPublication": "string",
      "CountryOfPublicationID": 1,
      "PublisherID": 1,
      "PublisherName": "Ava Chen",
      "Websites": [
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
| `CityOfPublication` | string |  |
| `CountryOfPublication` | string |  |
| `CountryOfPublicationID` | number |  |
| `PublisherID` | number |  |
| `PublisherName` | string |  |
| `Websites` | array<object> |  |

## Native endpoint

Through the native Bookvault API, this operation is `GET /Publisher` (base URL `https://api.bookvault.app/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-publishers.md) for the provider-specific parameters and requirements.

