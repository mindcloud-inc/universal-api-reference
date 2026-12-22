# Ninetailed: Create Or Update Tag



```
POST https://connect.mindcloud.co/v2/universal/apps/ninetailed/actions/create-or-update-tag/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ninetailed `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ninetailed/actions/create-or-update-tag/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "spaceId": "string",
    "environmentId": "master",
    "tagId": "string",
    "name": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ninetailed/actions/create-or-update-tag/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "spaceId": "string",
      "environmentId": "master",
      "tagId": "string",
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
| `spaceId` | string | yes | Contentful space ID. |
| `environmentId` | string | yes | Contentful environment ID, such as master. Default: `master`. |
| `tagId` | string | yes | Contentful tag ID. Must be unique within the environment. |
| `name` | string | yes | Tag display name. Must be unique within the environment. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Ninetailed API returns.

## Native endpoint

Through the native Ninetailed API, this operation is `PUT /spaces/:spaceId/environments/:environmentId/tags/:tagId` (base URL `https://api.contentful.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-or-update-tag.md) for the provider-specific parameters and requirements.

