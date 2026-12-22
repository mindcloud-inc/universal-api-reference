# Routee: Get total number of contacts in mailing list

Retrieves total number of contacts in mailing list from Routee.

```
POST https://connect.mindcloud.co/v2/universal/apps/routee/actions/get-total-number-of-contacts-in-mailing-list/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Routee `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/routee/actions/get-total-number-of-contacts-in-mailing-list/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/routee/actions/get-total-number-of-contacts-in-mailing-list/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | the ID of the mailing list |

## Response

```json
{
  "success": true,
  "data": [
    {
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `total` | number |  |

## Native endpoint

Through the native Routee API, this operation is `GET /addressbooks/:id/emails/total` (base URL `https://connect.routee.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-total-number-of-contacts-in-mailing-list.md) for the provider-specific parameters and requirements.

