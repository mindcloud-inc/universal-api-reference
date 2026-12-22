# Sendblue: Delete Multiple Contacts

Deletes multiple contacts from Sendblue.

```
POST https://connect.mindcloud.co/v2/universal/apps/sendblue/actions/delete-multiple-contacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sendblue `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sendblue/actions/delete-multiple-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "contactIds[]": "+14155550123"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sendblue/actions/delete-multiple-contacts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "contactIds[]": "+14155550123"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `contactIds[]` | array<string> | yes | Array of phone numbers in E.164 format to delete. Example: `+14155550123`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "amount": 1,
      "failures": 1,
      "results": [
        {
          "error": "string",
          "phoneNumber": "string",
          "success": true
        }
      ],
      "status": "string",
      "successes": 1,
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amount` | number |  |
| `failures` | number |  |
| `results[].error` | string |  |
| `results[].phoneNumber` | string |  |
| `results[].success` | boolean |  |
| `status` | string |  |
| `successes` | number |  |
| `total` | number |  |

## Native endpoint

Through the native Sendblue API, this operation is `DELETE /api/v2/contacts` (base URL `https://api.sendblue.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-multiple-contacts.md) for the provider-specific parameters and requirements.

