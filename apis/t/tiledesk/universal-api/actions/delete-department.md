# Tiledesk: Delete Department

Deletes a department from the current Tiledesk project.

```
POST https://connect.mindcloud.co/v2/universal/apps/tiledesk/actions/delete-department/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tiledesk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tiledesk/actions/delete-department/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "depId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tiledesk/actions/delete-department/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "depId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `depId` | string | yes | The department identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_id": "string",
      "message": "string",
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_id` | string |  |
| `message` | string |  |
| `success` | boolean |  |

## Native endpoint

Through the native Tiledesk API, this operation is `DELETE /{{credentials.projectId}}/departments/:depId` (base URL `https://api.tiledesk.com/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-department.md) for the provider-specific parameters and requirements.

