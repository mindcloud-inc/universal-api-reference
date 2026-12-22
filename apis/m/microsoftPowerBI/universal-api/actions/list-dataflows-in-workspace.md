# Microsoft Power BI: List Dataflows in Workspace



```
POST https://connect.mindcloud.co/v2/universal/apps/microsoftPowerBI/actions/list-dataflows-in-workspace/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Microsoft Power BI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoftPowerBI/actions/list-dataflows-in-workspace/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "groupId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/microsoftPowerBI/actions/list-dataflows-in-workspace/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "groupId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `groupId` | string | yes | The workspace ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "configuredBy": "string",
      "description": "string",
      "modelUrl": "https://example.com",
      "name": "Ava Chen",
      "objectId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `configuredBy` | string | The dataflow owner. |
| `description` | string | The dataflow description. |
| `modelUrl` | string | A URL to the dataflow definition file. |
| `name` | string | The dataflow name. |
| `objectId` | string | The dataflow ID. |

## Native endpoint

Through the native Microsoft Power BI API, this operation is `GET groups/[:groupId]/dataflows` (base URL `https://api.powerbi.com/v1.0/myorg`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-dataflows-in-workspace.md) for the provider-specific parameters and requirements.

