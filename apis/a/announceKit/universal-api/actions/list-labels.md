# AnnounceKit: List Labels

Retrieves labels for a project in AnnounceKit.

```
POST https://connect.mindcloud.co/v2/universal/apps/announceKit/actions/list-labels/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AnnounceKit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/announceKit/actions/list-labels/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "66505"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/announceKit/actions/list-labels/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "66505"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | string | yes | AnnounceKit project id used to retrieve labels. Defaults to the project id provided for this build. Default: `66505`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string | AnnounceKit label id. |
| `name` | string | AnnounceKit label name. |

## Native endpoint

Through the native AnnounceKit API, this operation is `POST /gq/v2` (base URL `https://announcekit.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-labels.md) for the provider-specific parameters and requirements.

