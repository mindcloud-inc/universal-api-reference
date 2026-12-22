# Selzy: Get Total Contact Count

Retrieves the total contact count for a Selzy user.

```
POST https://connect.mindcloud.co/v2/universal/apps/selzy/actions/get-total-contact-count/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Selzy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/selzy/actions/get-total-contact-count/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "login": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/selzy/actions/get-total-contact-count/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "login": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `login` | string | yes | Selzy user login, as shown in the Selzy account, not necessarily the email address. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "result": {
        "total": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `result.total` | number |  |

## Native endpoint

Through the native Selzy API, this operation is `POST getTotalContactsCount` (base URL `https://api.selzy.com/en/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-total-contact-count.md) for the provider-specific parameters and requirements.

