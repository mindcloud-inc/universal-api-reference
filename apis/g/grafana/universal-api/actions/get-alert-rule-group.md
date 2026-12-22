# Grafana: Get Alert Rule Group

Retrieves an alert rule group from Grafana.

```
POST https://connect.mindcloud.co/v2/universal/apps/grafana/actions/get-alert-rule-group/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Grafana `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/grafana/actions/get-alert-rule-group/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "folderUid": "string",
    "group": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/grafana/actions/get-alert-rule-group/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "folderUid": "string",
      "group": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `folderUid` | string | yes | The folder UID. |
| `group` | string | yes | The alert rule group name. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "folderUid": "string",
      "interval": "string",
      "name": "Ava Chen",
      "rules": [
        {
          "uid": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `folderUid` | string |  |
| `interval` | string |  |
| `name` | string |  |
| `rules[].uid` | string |  |

## Native endpoint

Through the native Grafana API, this operation is `GET /v1/provisioning/folder/:FolderUID/rule-groups/:Group` (base URL `https://apps78aa.grafana.net/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-alert-rule-group.md) for the provider-specific parameters and requirements.

