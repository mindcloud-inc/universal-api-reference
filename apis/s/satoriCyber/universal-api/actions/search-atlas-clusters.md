# Satori Cyber: Search Atlas Clusters

Finds Atlas clusters in Satori Cyber.

```
POST https://connect.mindcloud.co/v2/universal/apps/satoriCyber/actions/search-atlas-clusters/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Satori Cyber `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/satoriCyber/actions/search-atlas-clusters/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountId": "94c20cf0-e590-4f8a-becb-510f75be7f8e"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/satoriCyber/actions/search-atlas-clusters/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accountId": "94c20cf0-e590-4f8a-becb-510f75be7f8e"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accountId` | string | yes | Satori account ID for authorization analytics scope. Example: `94c20cf0-e590-4f8a-becb-510f75be7f8e`. |
| `search` | string | no | Optional search string for atlas cluster matching. Example: `atlas-prod`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "records": [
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
| `count` | number |  |
| `records` | array<object> |  |

## Native endpoint

Through the native Satori Cyber API, this operation is `GET /api/v1/authorization-analytics/search-atlas-clusters` (base URL `https://app.satoricyber.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-atlas-clusters.md) for the provider-specific parameters and requirements.

