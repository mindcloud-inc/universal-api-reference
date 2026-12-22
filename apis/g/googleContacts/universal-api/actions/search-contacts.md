# Google Contacts: Search Contacts

Finds contacts in Google Contacts by search query.

```
POST https://connect.mindcloud.co/v2/universal/apps/googleContacts/actions/search-contacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Contacts `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleContacts/actions/search-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "string",
    "readMask": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/googleContacts/actions/search-contacts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "string",
      "readMask": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | Search text for matching contacts. |
| `readMask` | string | yes | Fields to include for each matched contact. |
| `pageSize` | number | no |  |
| `sources` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "results": [
        {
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
          }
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
| `results[].person.emailAddresses[].metadata.primary` | boolean |  |
| `results[].person.emailAddresses[].metadata.source.id` | string |  |
| `results[].person.emailAddresses[].metadata.source.type` | string |  |
| `results[].person.emailAddresses[].metadata.sourcePrimary` | boolean |  |
| `results[].person.emailAddresses[].value` | string |  |
| `results[].person.etag` | string |  |
| `results[].person.metadata.objectType` | string |  |
| `results[].person.metadata.sources[].etag` | string |  |
| `results[].person.metadata.sources[].id` | string |  |
| `results[].person.metadata.sources[].type` | string |  |
| `results[].person.metadata.sources[].updateTime` | date |  |
| `results[].person.names[].displayName` | string |  |
| `results[].person.names[].displayNameLastFirst` | string |  |
| `results[].person.names[].familyName` | string |  |
| `results[].person.names[].givenName` | string |  |
| `results[].person.names[].metadata.primary` | boolean |  |
| `results[].person.names[].metadata.source.id` | string |  |
| `results[].person.names[].metadata.source.type` | string |  |
| `results[].person.names[].metadata.sourcePrimary` | boolean |  |
| `results[].person.names[].unstructuredName` | string |  |
| `results[].person.resourceName` | string |  |

## Native endpoint

Through the native Google Contacts API, this operation is `GET /v1/people\:searchContacts` (base URL `https://people.googleapis.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-contacts.md) for the provider-specific parameters and requirements.

