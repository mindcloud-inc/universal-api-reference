# Paradym: Retrieve Mdoc Credential Template

Retrieves an mdoc credential template from Paradym.

```
POST https://connect.mindcloud.co/v2/universal/apps/paradym/actions/retrieve-mdoc-credential-template/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Paradym `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/paradym/actions/retrieve-mdoc-credential-template/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "credentialTemplateId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/paradym/actions/retrieve-mdoc-credential-template/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "credentialTemplateId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `credentialTemplateId` | string | yes | Template to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "archivedAt": {},
      "attributes": {
        "org": {
          "mindcloud": {
            "test": {
              "card": {
                "properties": {
                  "fullName": {
                    "description": "Ava Chen",
                    "name": "Ava Chen",
                    "required": true,
                    "type": "Ava Chen"
                  }
                }
              }
            }
          }
        }
      },
      "createdAt": "string",
      "description": "string",
      "format": "string",
      "id": "string",
      "issuer": {
        "keyType": "string",
        "signer": "string"
      },
      "name": "Ava Chen",
      "type": "string",
      "updatedAt": "string",
      "validUntil": {
        "future": {
          "years": 1
        }
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archivedAt` | object |  |
| `attributes.org.mindcloud.test.card.properties.fullName.description` | string |  |
| `attributes.org.mindcloud.test.card.properties.fullName.name` | string |  |
| `attributes.org.mindcloud.test.card.properties.fullName.required` | boolean |  |
| `attributes.org.mindcloud.test.card.properties.fullName.type` | string |  |
| `createdAt` | string |  |
| `description` | string |  |
| `format` | string |  |
| `id` | string |  |
| `issuer.keyType` | string |  |
| `issuer.signer` | string |  |
| `name` | string |  |
| `type` | string |  |
| `updatedAt` | string |  |
| `validUntil.future.years` | number |  |

## Native endpoint

Through the native Paradym API, this operation is `GET /projects/:projectId/templates/credentials/mdoc/:credentialTemplateId` (base URL `https://api.paradym.id/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-mdoc-credential-template.md) for the provider-specific parameters and requirements.

