# NetSuite - Basic: Get Record Fields

Retrieves details for the record fields in NetSuite.

```
POST https://connect.mindcloud.co/v2/universal/apps/netSuiteBasic/actions/get-record-fields/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NetSuite - Basic `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/netSuiteBasic/actions/get-record-fields/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "recordType": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/netSuiteBasic/actions/get-record-fields/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "recordType": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `recordType` | list<string> | yes | NetSuite REST record type name. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "links": [
        {
          "href": "https://example.com",
          "mediaType": "https://example.com",
          "rel": "https://example.com"
        }
      ],
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `links` | array<object> |  |
| `links[].href` | string |  |
| `links[].mediaType` | string |  |
| `links[].rel` | string |  |
| `name` | string |  |

## Native endpoint

Through the native NetSuite - Basic API, this operation is `GET /record/v1/metadata-catalog/:recordType` (base URL `https://{{credentials.accountDomain}}.suitetalk.api.netsuite.com/services/rest`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-record-fields.md) for the provider-specific parameters and requirements.

