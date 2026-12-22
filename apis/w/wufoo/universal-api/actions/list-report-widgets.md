# Wufoo: List Report Widgets

Retrieves widgets from a specific Wufoo report.

```
POST https://connect.mindcloud.co/v2/universal/apps/wufoo/actions/list-report-widgets/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Wufoo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wufoo/actions/list-report-widgets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "identifier": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wufoo/actions/list-report-widgets/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "identifier": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `identifier` | string | yes | The report hash or identifier whose widgets to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "hash": "string",
      "name": "Ava Chen",
      "size": "string",
      "type": "string",
      "typeDesc": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `hash` | string | The widget identifier. |
| `name` | string | The widget name. |
| `size` | string | The widget size. |
| `type` | string | The widget type. |
| `typeDesc` | string | The widget type description. |

## Native endpoint

Through the native Wufoo API, this operation is `GET /reports/:identifier/widgets.json` (base URL `https://{{credentials.subdomain}}.wufoo.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-report-widgets.md) for the provider-specific parameters and requirements.

