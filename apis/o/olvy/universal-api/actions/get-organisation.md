# Olvy: Get Organisation

Retrieves organisation details from Olvy.

```
POST https://connect.mindcloud.co/v2/universal/apps/olvy/actions/get-organisation/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Olvy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/olvy/actions/get-organisation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/olvy/actions/get-organisation/run', {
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
        "organisation": {
          "alias": "string",
          "id": "string",
          "name": "Ava Chen",
          "website": "string"
        }
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object | GraphQL response envelope. |
| `data.organisation` | object | Organisation returned by the workspace query. |
| `data.organisation.alias` | string | Workspace alias. |
| `data.organisation.id` | string | Organisation identifier. |
| `data.organisation.name` | string | Organisation display name. |
| `data.organisation.website` | string | Organisation website URL. |

## Native endpoint

Through the native Olvy API, this operation is `POST /` (base URL `https://app.olvy.co/api/v2/graphql`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-organisation.md) for the provider-specific parameters and requirements.

