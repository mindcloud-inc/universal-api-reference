# GitScrum: Get Workspace

Retrieves details for a specific GitScrum workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/gitScrum/actions/get-workspace/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GitScrum `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gitScrum/actions/get-workspace/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "slug": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gitScrum/actions/get-workspace/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "slug": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `slug` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "favicon": "string",
      "header_color": "string",
      "is_only_workspace": true,
      "is_owner": true,
      "is_subscription_workspace": true,
      "logged_user_role": {},
      "logo": "string",
      "my_company_default": true,
      "name": "Ava Chen",
      "settings": {},
      "slug": "string",
      "uuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `favicon` | string |  |
| `header_color` | string |  |
| `is_only_workspace` | boolean |  |
| `is_owner` | boolean |  |
| `is_subscription_workspace` | boolean |  |
| `logged_user_role` | object |  |
| `logo` | string |  |
| `my_company_default` | boolean |  |
| `name` | string |  |
| `settings` | object |  |
| `slug` | string |  |
| `uuid` | string |  |

## Native endpoint

Through the native GitScrum API, this operation is `GET /companies/:slug` (base URL `https://services.gitscrum.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-workspace.md) for the provider-specific parameters and requirements.

