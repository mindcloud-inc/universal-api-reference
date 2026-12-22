# Airzone Cloud: Update Installation Group

Updates all devices in an installation group in Airzone Cloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/airzoneCloud/actions/update-installation-group/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Airzone Cloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/airzoneCloud/actions/update-installation-group/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "groupId": "string",
    "installationId": "string",
    "params": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/airzoneCloud/actions/update-installation-group/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "groupId": "string",
      "installationId": "string",
      "params": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `groupId` | string | yes | The Airzone installation group identifier. |
| `installationId` | string | yes | The Airzone installation identifier. |
| `params` | object | yes | Object of group climate changes to apply, such as `power`, `mode`, `setpoint`, or `speed`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `opts` | object | no | Optional object for extra settings, such as `units` when sending a setpoint. |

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
| `success` | boolean | Whether the installation group update request succeeded. |

## Native endpoint

Through the native Airzone Cloud API, this operation is `PUT /installations/{installationId}/group/{groupId}` (base URL `https://m.airzonecloud.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-installation-group.md) for the provider-specific parameters and requirements.

