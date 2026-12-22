# Lettr: Get Template Merge Tags By Version



```
POST https://connect.mindcloud.co/v2/universal/apps/lettr/actions/get-template-merge-tags-by-version/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lettr `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lettr/actions/get-template-merge-tags-by-version/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lettr/actions/get-template-merge-tags-by-version/run', {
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
| `slug` | string | yes | Template slug. |
| `version` | number | no | Template version number. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "merge_tags": {
          "key": "string",
          "required": true
        },
        "project_id": 1,
        "template_slug": "string",
        "version": 1
      },
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object | Merge tag payload. |
| `data.merge_tags` | array<object> | Merge tags for the template version. |
| `data.merge_tags.key` | string | Merge tag key. |
| `data.merge_tags.required` | boolean | Whether the merge tag is required. |
| `data.project_id` | number | Project ID. |
| `data.template_slug` | string | Template slug. |
| `data.version` | number | Template version number. |
| `message` | string | Merge tag retrieval status message. |

## Native endpoint

Through the native Lettr API, this operation is `GET /templates/:slug/merge-tags` (base URL `https://app.lettr.com/api/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-template-merge-tags-by-version.md) for the provider-specific parameters and requirements.

