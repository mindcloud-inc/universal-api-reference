# Selzy: Get Contact Count

Retrieves the contact count for a Selzy list.

```
POST https://connect.mindcloud.co/v2/universal/apps/selzy/actions/get-contact-count/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Selzy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/selzy/actions/get-contact-count/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "listId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/selzy/actions/get-contact-count/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "listId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `listId` | number | yes | List code to search within. |
| `params[type]` | string | no | Search contact type: address or phone. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `params[search]` | string | no | Substring to search within email or phone values. |
| `params[tagId]` | number | no | Filter by a specific tag ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "result": {
        "count": 1,
        "listId": 1,
        "searchParams": {
          "type": "string"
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
| `result.count` | number |  |
| `result.listId` | number |  |
| `result.searchParams.type` | string |  |

## Native endpoint

Through the native Selzy API, this operation is `POST getContactCount` (base URL `https://api.selzy.com/en/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-contact-count.md) for the provider-specific parameters and requirements.

