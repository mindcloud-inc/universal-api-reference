# Routee: Get info about template

Retrieves info about template from Routee.

```
POST https://connect.mindcloud.co/v2/universal/apps/routee/actions/get-info-about-template/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Routee `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/routee/actions/get-info-about-template/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "templateId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/routee/actions/get-info-about-template/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "templateId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `templateId` | string | yes | ID of the template uploaded in the service. Use this method to get the template ID (use either real_id or id parameter from the reply) |

## Response

```json
{
  "success": true,
  "data": [
    {
      "body": "string",
      "category": "string",
      "category_info": [
        [
          "string"
        ]
      ],
      "created": "string",
      "full_description": "string",
      "id": "string",
      "mark": "string",
      "mark_count": "string",
      "meta_description": "string",
      "name": "Ava Chen",
      "name_slug": "Ava Chen",
      "preview": "string",
      "real_id": 1,
      "tags": [
        [
          "string"
        ]
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `body` | string |  |
| `category` | string |  |
| `category_info[]` | array |  |
| `created` | string |  |
| `full_description` | string |  |
| `id` | string |  |
| `mark` | string |  |
| `mark_count` | string |  |
| `meta_description` | string |  |
| `name` | string |  |
| `name_slug` | string |  |
| `preview` | string |  |
| `real_id` | number |  |
| `tags[]` | array |  |

## Native endpoint

Through the native Routee API, this operation is `GET /template/:templateId` (base URL `https://connect.routee.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-info-about-template.md) for the provider-specific parameters and requirements.

