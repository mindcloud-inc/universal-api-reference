# Campaign Refinery: Get Contacts

Retrieves all contacts from Campaign Refinery.

```
POST https://connect.mindcloud.co/v2/universal/apps/campaignRefinery/actions/get-contacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Campaign Refinery `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/campaignRefinery/actions/get-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/campaignRefinery/actions/get-contacts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `q` | string | no | Search term for contacts by name or email. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_metadata": {
        "total_count": 1
      },
      "contacts": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_metadata.total_count` | number | Total matching contacts reported by Campaign Refinery. |
| `contacts` | array<object> | Contacts returned by Campaign Refinery. |

## Native endpoint

Through the native Campaign Refinery API, this operation is `GET /contacts/get-contacts` (base URL `https://app.campaignrefinery.com/rest`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-contacts.md) for the provider-specific parameters and requirements.

