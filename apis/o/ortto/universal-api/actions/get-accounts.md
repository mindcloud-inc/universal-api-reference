# Ortto: Get Accounts



```
POST https://connect.mindcloud.co/v2/universal/apps/ortto/actions/get-accounts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ortto `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ortto/actions/get-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fields[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ortto/actions/get-accounts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fields[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fields[]` | array<string> | yes | Account field IDs to return, such as str::name. |
| `limit` | number | no | Maximum number of accounts to return. |
| `offset` | number | no | Number of accounts to skip. |
| `sortByFieldId` | string | no | Account field ID to sort by. |
| `sortOrder` | string | no | Sort direction. |
| `q` | string | no | Search accounts by name. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accounts": [
        {
          "fields": {
            "str:o:name": "Ava Chen"
          },
          "id": "string"
        }
      ],
      "cursorId": "string",
      "hasMore": true,
      "meta": {
        "totalContacts": 1,
        "totalMatches": 1,
        "totalOrganizations": 1,
        "totalSubscribers": 1
      },
      "nextOffset": 1,
      "offset": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accounts[].fields.str:o:name` | string |  |
| `accounts[].id` | string |  |
| `cursorId` | string |  |
| `hasMore` | boolean |  |
| `meta.totalContacts` | number |  |
| `meta.totalMatches` | number |  |
| `meta.totalOrganizations` | number |  |
| `meta.totalSubscribers` | number |  |
| `nextOffset` | number |  |
| `offset` | number |  |

## Native endpoint

Through the native Ortto API, this operation is `POST /accounts/get` (base URL `{{credentials.apiBaseUrl}}/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-accounts.md) for the provider-specific parameters and requirements.

