# Attio: Search Records

Finds records in Attio by fuzzy search.

```
POST https://connect.mindcloud.co/v2/universal/apps/attio/actions/search-records/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Attio `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/attio/actions/search-records/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "string",
    "objects[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/attio/actions/search-records/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "string",
      "objects[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | Query string to search for. An empty string returns a default set of results. |
| `objects[]` | array<string> | yes | One or more Attio object slugs or UUIDs to search within. |
| `limit` | number | no | Maximum number of results to return. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "emailAddresses": [
        "ava@example.com"
      ],
      "id": {},
      "objectSlug": "string",
      "phoneNumbers": [
        "string"
      ],
      "recordImage": "string",
      "recordText": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `emailAddresses` | array<string> | Matched email addresses for the record. |
| `id` | object | Record identifier payload containing workspace, object, and record ids. |
| `objectSlug` | string | Object slug for the matched record. |
| `phoneNumbers` | array<string> | Matched phone numbers for the record. |
| `recordImage` | string | Record image URL when available. |
| `recordText` | string | Primary display text for the matched record. |

## Native endpoint

Through the native Attio API, this operation is `POST /v2/objects/records/search` (base URL `https://api.attio.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-records.md) for the provider-specific parameters and requirements.

