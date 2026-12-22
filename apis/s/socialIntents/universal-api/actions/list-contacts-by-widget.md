# Social Intents: List Contacts By Widget

Retrieves contacts from Social Intents by widget ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/socialIntents/actions/list-contacts-by-widget/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Social Intents `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/socialIntents/actions/list-contacts-by-widget/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "widgetId": "2c9faa989d21dff3019d2b3dd6670023"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/socialIntents/actions/list-contacts-by-widget/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "widgetId": "2c9faa989d21dff3019d2b3dd6670023"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `widgetId` | string | yes | Filter contacts by widget ID. Example: `2c9faa989d21dff3019d2b3dd6670023`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Social Intents API returns.

## Native endpoint

Through the native Social Intents API, this operation is `GET /contacts` (base URL `https://www.socialintents.com/v1/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-contacts-by-widget.md) for the provider-specific parameters and requirements.

