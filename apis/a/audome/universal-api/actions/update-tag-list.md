# Audome: Update Tag List

Updates an existing tag list in Audome.

```
POST https://connect.mindcloud.co/v2/universal/apps/audome/actions/update-tag-list/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Audome `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/audome/actions/update-tag-list/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Mix Feedback",
    "taglistUuid": "968fc9b0-2f72-11f1-b639-d9947e744b2d"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/audome/actions/update-tag-list/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Mix Feedback",
      "taglistUuid": "968fc9b0-2f72-11f1-b639-d9947e744b2d"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | yes | Updated name for the tag list. Example: `Mix Feedback`. |
| `taglistUuid` | string | yes | Numeric tag-list identifier. Example: `968fc9b0-2f72-11f1-b639-d9947e744b2d`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Audome API returns.

## Native endpoint

Through the native Audome API, this operation is `PATCH /tag-lists/:taglistUuid` (base URL `https://app.audome.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-tag-list.md) for the provider-specific parameters and requirements.

