# Mendix: Delete Project

Deletes an existing project from Mendix.

```
POST https://connect.mindcloud.co/v2/universal/apps/mendix/actions/delete-project/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mendix `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mendix/actions/delete-project/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "d92064a5-b1fd-4be4-97db-53fc90201d1c"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mendix/actions/delete-project/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "d92064a5-b1fd-4be4-97db-53fc90201d1c"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | string | yes | The unique identifier of a project. Example: `d92064a5-b1fd-4be4-97db-53fc90201d1c`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `success` | boolean | Mendix documents an accepted no-body response; this connector field represents request completion. |

## Native endpoint

Through the native Mendix API, this operation is `DELETE /projects/:projectId` (base URL `https://projects-api.home.mendix.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-project.md) for the provider-specific parameters and requirements.

