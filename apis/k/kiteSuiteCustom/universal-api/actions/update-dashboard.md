# Kite Suite: Update Dashboard



```
POST https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/update-dashboard/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kite Suite `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/update-dashboard/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "body": {},
    "name": "Ava Chen",
    "privacy": "string",
    "widgetName": "Ava Chen",
    "type": "string",
    "project": "string",
    "sprint": "string",
    "lists[]": [
      "string"
    ],
    "estimateBy": "string",
    "groupBy": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/update-dashboard/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "body": {},
      "name": "Ava Chen",
      "privacy": "string",
      "widgetName": "Ava Chen",
      "type": "string",
      "project": "string",
      "sprint": "string",
      "lists[]": ["string"],
      "estimateBy": "string",
      "groupBy": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | dashboardID |
| `body` | object | yes | Request body |
| `name` | string | yes |  |
| `privacy` | string | yes |  |
| `widgetName` | string | yes |  |
| `type` | string | yes |  |
| `project` | string | yes |  |
| `sprint` | string | yes |  |
| `lists[]` | array | yes |  |
| `estimateBy` | string | yes |  |
| `groupBy` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_id": "string",
      "createAt": "string",
      "layout": "string",
      "name": "Ava Chen",
      "owner": "string",
      "privacy": "string",
      "updatedAt": "string",
      "widgets": [
        "string"
      ],
      "workspace": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_id` | string | The auto-generated id of the dashboard |
| `createAt` | string | Creation time of dashboard |
| `layout` | string | Layout selected |
| `name` | string | Name of dashboard |
| `owner` | string | Owner of dashboard |
| `privacy` | string | Privacy of dashboard |
| `updatedAt` | string | Updated time of dashboard |
| `widgets` | array | Widgets of dashboard |
| `workspace` | string | Workspace of dashboard |

## Native endpoint

Through the native Kite Suite API, this operation is `PATCH /api/v1/dashboard/:id` (base URL `https://api.kitesuite.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-dashboard.md) for the provider-specific parameters and requirements.

