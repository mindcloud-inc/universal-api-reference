# Freshsales Classic: List All Contacts

Retrieves contacts from a Freshsales Classic view.

```
POST https://connect.mindcloud.co/v2/universal/apps/freshsalesClassic/actions/list-all-contacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Freshsales Classic `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/freshsalesClassic/actions/list-all-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "viewId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/freshsalesClassic/actions/list-all-contacts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "viewId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `page` | number | no | Page number to return for the selected contact view. |
| `viewId` | number | yes | The contact view ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "city": "string",
      "country": "string",
      "displayName": "Ava Chen",
      "email": "ava@example.com",
      "firstName": "Ava",
      "id": 1,
      "jobTitle": "string",
      "lastName": "Chen",
      "leadScore": 1,
      "mobileNumber": "string",
      "openDealsAmount": "string",
      "state": "string",
      "tags": [
        "string"
      ],
      "wonDealsAmount": "string",
      "workNumber": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `city` | string |  |
| `country` | string |  |
| `displayName` | string |  |
| `email` | string |  |
| `firstName` | string |  |
| `id` | number |  |
| `jobTitle` | string |  |
| `lastName` | string |  |
| `leadScore` | number |  |
| `mobileNumber` | string |  |
| `openDealsAmount` | string |  |
| `state` | string |  |
| `tags` | array<string> |  |
| `wonDealsAmount` | string |  |
| `workNumber` | string |  |

## Native endpoint

Through the native Freshsales Classic API, this operation is `GET /contacts/view/:viewId` (base URL `https://{{credentials.bundleAlias}}/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-all-contacts.md) for the provider-specific parameters and requirements.

