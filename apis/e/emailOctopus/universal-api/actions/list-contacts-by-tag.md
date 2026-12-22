# EmailOctopus: List Contacts by Tag

Retrieves contacts from an EmailOctopus list by tag.

```
POST https://connect.mindcloud.co/v2/universal/apps/emailOctopus/actions/list-contacts-by-tag/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EmailOctopus `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/emailOctopus/actions/list-contacts-by-tag/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "listId": "string",
    "listTag": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/emailOctopus/actions/list-contacts-by-tag/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "listId": "string",
      "listTag": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `listId` | string | yes | The unique ID of the list. |
| `listTag` | string | yes | The tag value used to filter list contacts. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native EmailOctopus API returns.

## Native endpoint

Through the native EmailOctopus API, this operation is `GET /lists/:listId/tags/:listTag/contacts` (base URL `https://emailoctopus.com/api/1.6`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-contacts-by-tag.md) for the provider-specific parameters and requirements.

