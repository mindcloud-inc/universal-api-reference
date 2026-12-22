# Paradym: List Mdoc Credential Templates

Retrieves mdoc credential templates from Paradym.

```
POST https://connect.mindcloud.co/v2/universal/apps/paradym/actions/list-mdoc-credential-templates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Paradym `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/paradym/actions/list-mdoc-credential-templates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/paradym/actions/list-mdoc-credential-templates/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | no | Search templates by name. Example: `MindCloud Test Mdoc 20260402`. |
| `credentialType` | string | no | Filter templates by credential type. Example: `org.mindcloud.test.card`. |
| `archived` | boolean | no | Filter templates by archived state. |

## Response

```json
{
  "success": true,
  "data": [
    {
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
      "meta": {
        "filter": {
          "archived": true
        },
        "page": {
          "maxSize": "string",
          "size": "string"
        },
        "search": {
          "name": "Ava Chen"
        },
        "sort": [
          {
            "id": "string"
          }
        ]
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data[].archivedAt` | object |  |
| `data[].attributes.org.mindcloud.test.card.properties.fullName.description` | string |  |
| `data[].attributes.org.mindcloud.test.card.properties.fullName.name` | string |  |
| `data[].attributes.org.mindcloud.test.card.properties.fullName.required` | boolean |  |
| `data[].attributes.org.mindcloud.test.card.properties.fullName.type` | string |  |
| `data[].createdAt` | string |  |
| `data[].description` | string |  |
| `data[].format` | string |  |
| `data[].id` | string |  |
| `data[].issuer.keyType` | string |  |
| `data[].issuer.signer` | string |  |
| `data[].name` | string |  |
| `data[].type` | string |  |
| `data[].updatedAt` | string |  |
| `data[].validUntil.future.years` | number |  |
| `meta.filter.archived` | boolean |  |
| `meta.page.maxSize` | string |  |
| `meta.page.size` | string |  |
| `meta.search.name` | string |  |
| `meta.sort[].id` | string |  |

## Native endpoint

Through the native Paradym API, this operation is `GET /projects/:projectId/templates/credentials/mdoc` (base URL `https://api.paradym.id/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-mdoc-credential-templates.md) for the provider-specific parameters and requirements.

