# DitLead: Validate API Key



```
POST https://connect.mindcloud.co/v2/universal/apps/ditLead/actions/validate-api-key/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DitLead `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ditLead/actions/validate-api-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "keyType": "platform"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ditLead/actions/validate-api-key/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "keyType": "platform"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `keyType` | string | yes | Key classification to validate. DitLead documents `platform` and `system`. One of: `0`, `1`. Default: `platform`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "apiKeyData": {
          "_id": "string",
          "name": "Ava Chen"
        },
        "keyType": "string",
        "projectData": {
          "id": "string",
          "name": "Ava Chen",
          "slug": "string"
        }
      },
      "isValid": true,
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.apiKeyData._id` | string | Internal API key identifier. |
| `data.apiKeyData.name` | string | API key display name. |
| `data.keyType` | string | Validated key classification. |
| `data.projectData.id` | string | Internal project identifier for the validated key. |
| `data.projectData.name` | string | Project name for the validated key. |
| `data.projectData.slug` | string | Workspace slug for the validated key. |
| `isValid` | boolean | Whether the API key is valid. |
| `success` | boolean | Whether the validation request succeeded. |

## Native endpoint

Through the native DitLead API, this operation is `POST /v1/apikey/validate` (base URL `https://api.ditlead.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/validate-api-key.md) for the provider-specific parameters and requirements.

