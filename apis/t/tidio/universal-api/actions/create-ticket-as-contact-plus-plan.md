# Tidio: Create Ticket (As Contact) [Plus plan]

Creates a ticket as a contact in Tidio.

```
POST https://connect.mindcloud.co/v2/universal/apps/tidio/actions/create-ticket-as-contact-plus-plan/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tidio `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tidio/actions/create-ticket-as-contact-plus-plan/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "contactEmail": "ava@example.com",
    "subject": "string",
    "messageContent": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tidio/actions/create-ticket-as-contact-plus-plan/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "contactEmail": "ava@example.com",
      "subject": "string",
      "messageContent": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `contactEmail` | string | yes | Email address of the contact creating the ticket. |
| `subject` | string | yes | Subject line of the ticket. |
| `messageContent` | string | yes | Initial message body for the ticket. |
| `assignedDepartmentId` | string | no | Optional department UUID to assign the ticket to. |
| `customChannelId` | string | no | Optional custom channel identifier used for the ticket source. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "value": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `value` | string |  |

## Native endpoint

Through the native Tidio API, this operation is `POST /tickets/as-contact` (base URL `https://api.tidio.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-ticket-as-contact-plus-plan.md) for the provider-specific parameters and requirements.

