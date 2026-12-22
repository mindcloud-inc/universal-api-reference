# Moosend: Remove Multiple Subscribers

Deletes multiple subscribers from Moosend.

```
POST https://connect.mindcloud.co/v2/universal/apps/moosend/actions/remove-multiple-subscribers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Moosend `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moosend/actions/remove-multiple-subscribers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "mailingListId": "string",
    "emails": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/moosend/actions/remove-multiple-subscribers/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "mailingListId": "string",
      "emails": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `mailingListId` | string | yes | The ID of the email list that contains the subscribers you want to remove. |
| `emails` | object | yes | A list of subscriber email addresses that you want to remove from the email list. Use a comma (,) to separate the email addresses. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "emailsIgnored": 1,
      "emailsProcessed": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `emailsIgnored` | number |  |
| `emailsProcessed` | number |  |

## Native endpoint

Through the native Moosend API, this operation is `POST /subscribers/{{MailingListID}}/remove-many.json` (base URL `https://api.moosend.com/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/remove-multiple-subscribers.md) for the provider-specific parameters and requirements.

