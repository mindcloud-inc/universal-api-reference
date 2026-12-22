# Dripcel: Search Contacts

Finds contacts in Dripcel.

```
POST https://connect.mindcloud.co/v2/universal/apps/dripcel/actions/search-contacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dripcel `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dripcel/actions/search-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dripcel/actions/search-contacts/run', {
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
      "data": {
        "contacts": [
          {
            "cell": "string",
            "firstname": "Ava"
          }
        ],
        "creditsUsed": 1,
        "parsedRequest": {
          "options": {
            "limit": 1,
            "skip": 1
          },
          "projection": {
            "cell": 1,
            "firstname": 1
          }
        }
      },
      "ok": true,
      "requestId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.contacts[].cell` | string |  |
| `data.contacts[].firstname` | string |  |
| `data.creditsUsed` | number |  |
| `data.parsedRequest.options.limit` | number |  |
| `data.parsedRequest.options.skip` | number |  |
| `data.parsedRequest.projection.cell` | number |  |
| `data.parsedRequest.projection.firstname` | number |  |
| `ok` | boolean |  |
| `requestId` | string |  |

## Native endpoint

Through the native Dripcel API, this operation is `POST /contacts/search` (base URL `https://api.dripcel.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-contacts.md) for the provider-specific parameters and requirements.

