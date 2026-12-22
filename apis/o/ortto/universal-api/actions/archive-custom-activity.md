# Ortto: Archive Custom Activity



```
POST https://connect.mindcloud.co/v2/universal/apps/ortto/actions/archive-custom-activity/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ortto `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ortto/actions/archive-custom-activity/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "activityFieldId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ortto/actions/archive-custom-activity/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "activityFieldId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `activityFieldId` | string | yes | Custom activity field ID to archive. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "archivedActivity": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archivedActivity` | string |  |

## Native endpoint

Through the native Ortto API, this operation is `DELETE /definitions/activity/delete` (base URL `{{credentials.apiBaseUrl}}/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/archive-custom-activity.md) for the provider-specific parameters and requirements.

