# Apify: List Actor Versions

Retrieves actor versions for an Apify actor.

```
POST https://connect.mindcloud.co/v2/universal/apps/apify/actions/list-actor-versions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Apify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/apify/actions/list-actor-versions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "actorId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/apify/actions/list-actor-versions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "actorId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `actorId` | string | yes | The ID or username of the actor whose versions to list. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "applyEnvVarsToBuild": true,
      "buildTag": "string",
      "gitRepoUrl": "https://example.com",
      "sourceType": "string",
      "versionNumber": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `applyEnvVarsToBuild` | boolean |  |
| `buildTag` | string |  |
| `gitRepoUrl` | string |  |
| `sourceType` | string |  |
| `versionNumber` | string |  |

## Native endpoint

Through the native Apify API, this operation is `GET /v2/acts/:actorId/versions` (base URL `https://api.apify.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-actor-versions.md) for the provider-specific parameters and requirements.

