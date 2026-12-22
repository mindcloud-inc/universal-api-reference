# ModelsLab: List Generated Assets

Retrieves generated assets from ModelsLab.

```
POST https://connect.mindcloud.co/v2/universal/apps/modelsLab/actions/list-generated-assets/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ModelsLab `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/modelsLab/actions/list-generated-assets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/modelsLab/actions/list-generated-assets/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `page` | string | no | Page number for generated assets. |
| `per_page` | string | no | Number of assets to return per page, up to 30. |
| `type` | string | no | Generated asset type to list: image, video, voice, or 3d. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {}
      ],
      "pagination": {},
      "status": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> |  |
| `pagination` | object |  |
| `status` | string |  |
| `type` | string |  |

## Native endpoint

Through the native ModelsLab API, this operation is `POST /v6/assets_generated` (base URL `https://modelslab.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-generated-assets.md) for the provider-specific parameters and requirements.

