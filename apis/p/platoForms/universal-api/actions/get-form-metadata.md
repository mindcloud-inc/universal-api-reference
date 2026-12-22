# PlatoForms: Get Form Metadata

Retrieves metadata for a form from PlatoForms.

```
POST https://connect.mindcloud.co/v2/universal/apps/platoForms/actions/get-form-metadata/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PlatoForms `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/platoForms/actions/get-form-metadata/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "form_identifier": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/platoForms/actions/get-form-metadata/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "form_identifier": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `form_identifier` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_date": "2026-05-07T12:00:00.000Z",
      "current_version_submission": "string",
      "folder": {},
      "id": "string",
      "is_published": "string",
      "modified_date": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "pdf": {},
      "published_url": "https://example.com",
      "published_version": "string",
      "total_submission": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_date` | date |  |
| `current_version_submission` | string |  |
| `folder` | object |  |
| `id` | string |  |
| `is_published` | string |  |
| `modified_date` | date |  |
| `name` | string |  |
| `pdf` | object |  |
| `published_url` | string |  |
| `published_version` | string |  |
| `total_submission` | string |  |

## Native endpoint

Through the native PlatoForms API, this operation is `GET /form/{{form_identifier}}/` (base URL `https://api.platoforms.com/v4`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-form-metadata.md) for the provider-specific parameters and requirements.

