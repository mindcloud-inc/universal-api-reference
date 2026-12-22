# Google Contacts: Batch Get People

Retrieves multiple people from Google Contacts by resource name.

```
POST https://connect.mindcloud.co/v2/universal/apps/googleContacts/actions/batch-get-people/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Contacts `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleContacts/actions/batch-get-people/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "resourceNames": "Ava Chen",
    "personFields": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/googleContacts/actions/batch-get-people/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "resourceNames": "Ava Chen",
      "personFields": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `resourceNames` | string<string> | yes | Person resource name (for now, pass one value, e.g. people/c123). |
| `personFields` | string | yes |  |
| `sources` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "responses": [
        {
          "httpStatusCode": 1,
          "person": {
            "emailAddresses": [
              {
                "metadata": {
                  "primary": true,
                  "source": {
                    "id": "ava@example.com",
                    "type": "ava@example.com"
                  },
                  "sourcePrimary": true
                },
                "value": "ava@example.com"
              }
            ],
            "etag": "string",
            "metadata": {
              "objectType": "string",
              "sources": [
                {
                  "etag": "string",
                  "id": "string",
                  "type": "string",
                  "updateTime": "2026-05-07T12:00:00.000Z"
                }
              ]
            },
            "names": [
              {
                "displayName": "Ava Chen",
                "displayNameLastFirst": "Ava Chen",
                "familyName": "Ava Chen",
                "givenName": "Ava Chen",
                "metadata": {
                  "primary": true,
                  "source": {
                    "id": "Ava Chen",
                    "type": "Ava Chen"
                  },
                  "sourcePrimary": true
                },
                "unstructuredName": "Ava Chen"
              }
            ],
            "resourceName": "Ava Chen"
          },
          "requestedResourceName": "Ava Chen"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `responses[].httpStatusCode` | number |  |
| `responses[].person.emailAddresses[].metadata.primary` | boolean |  |
| `responses[].person.emailAddresses[].metadata.source.id` | string |  |
| `responses[].person.emailAddresses[].metadata.source.type` | string |  |
| `responses[].person.emailAddresses[].metadata.sourcePrimary` | boolean |  |
| `responses[].person.emailAddresses[].value` | string |  |
| `responses[].person.etag` | string |  |
| `responses[].person.metadata.objectType` | string |  |
| `responses[].person.metadata.sources[].etag` | string |  |
| `responses[].person.metadata.sources[].id` | string |  |
| `responses[].person.metadata.sources[].type` | string |  |
| `responses[].person.metadata.sources[].updateTime` | date |  |
| `responses[].person.names[].displayName` | string |  |
| `responses[].person.names[].displayNameLastFirst` | string |  |
| `responses[].person.names[].familyName` | string |  |
| `responses[].person.names[].givenName` | string |  |
| `responses[].person.names[].metadata.primary` | boolean |  |
| `responses[].person.names[].metadata.source.id` | string |  |
| `responses[].person.names[].metadata.source.type` | string |  |
| `responses[].person.names[].metadata.sourcePrimary` | boolean |  |
| `responses[].person.names[].unstructuredName` | string |  |
| `responses[].person.resourceName` | string |  |
| `responses[].requestedResourceName` | string |  |

## Native endpoint

Through the native Google Contacts API, this operation is `GET /v1/people\:batchGet` (base URL `https://people.googleapis.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/batch-get-people.md) for the provider-specific parameters and requirements.

