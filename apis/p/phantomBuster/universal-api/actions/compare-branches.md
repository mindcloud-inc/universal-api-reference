# PhantomBuster: Compare Branches

Retrieves differences between branches in PhantomBuster.

```
POST https://connect.mindcloud.co/v2/universal/apps/phantomBuster/actions/compare-branches/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PhantomBuster `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/phantomBuster/actions/compare-branches/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/phantomBuster/actions/compare-branches/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | yes | Name of the script branch to fetch the diff from. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "diffLength": 1,
      "id": "string",
      "name": "Ava Chen",
      "releaseVisibility": "string",
      "stagingVisibility": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `diffLength` | number |  |
| `id` | string |  |
| `name` | string |  |
| `releaseVisibility` | string |  |
| `stagingVisibility` | string |  |

## Native endpoint

Through the native PhantomBuster API, this operation is `GET /branches/diff` (base URL `https://api.phantombuster.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/compare-branches.md) for the provider-specific parameters and requirements.

