# Satori Cyber: Search Authorization Analytics

Finds authorization analytics records in Satori Cyber.

```
POST https://connect.mindcloud.co/v2/universal/apps/satoriCyber/actions/search-authorization-analytics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Satori Cyber `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/satoriCyber/actions/search-authorization-analytics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountId": "acc_12345"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/satoriCyber/actions/search-authorization-analytics/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accountId": "acc_12345"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accountId` | string | yes | Satori account ID. Example: `acc_12345`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "dataStoreMaps": {},
      "nextPageToken": "string",
      "records": [
        {}
      ],
      "scopeMaps": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number |  |
| `dataStoreMaps` | object |  |
| `nextPageToken` | string |  |
| `records` | array<object> |  |
| `scopeMaps` | object |  |

## Native endpoint

Through the native Satori Cyber API, this operation is `GET /api/v1/authorization-analytics/:accountId/query` (base URL `https://app.satoricyber.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-authorization-analytics.md) for the provider-specific parameters and requirements.

