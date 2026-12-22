# Carbone.io: Update Template

Updates a template in Carbone.io.

```
POST https://connect.mindcloud.co/v2/universal/apps/carboneio/actions/update-template/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Carbone.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/carboneio/actions/update-template/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "templateIdOrVersionId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/carboneio/actions/update-template/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "templateIdOrVersionId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `category` | string | no | Category used to organize the template. |
| `comment` | string | no | Template comment. |
| `name` | string | no | Template name. |
| `tags[]` | array<string> | no | List of tags to assign to the template. |
| `templateIdOrVersionId` | string | yes | Template ID (64-bit) or Version ID (SHA-256) to update. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `deployedAt` | number | no | UTC Unix timestamp that marks the deployed template version. |
| `expireAt` | number | no | UTC Unix timestamp after which the template is deleted. |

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
| `success` | boolean | Whether the template metadata update succeeded. |

## Native endpoint

Through the native Carbone.io API, this operation is `PATCH /template/[:templateId-or-versionId]` (base URL `https://api.carbone.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-template.md) for the provider-specific parameters and requirements.

