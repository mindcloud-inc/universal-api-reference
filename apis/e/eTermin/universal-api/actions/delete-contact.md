# eTermin: Delete Contact

Deletes an existing contact from eTermin.

```
POST https://connect.mindcloud.co/v2/universal/apps/eTermin/actions/delete-contact/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a eTermin `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eTermin/actions/delete-contact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eTermin/actions/delete-contact/run', {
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
| `email` | string | no | E-Mail of the contact (this can lead to the deletion of multiple contacts with the same Email) |
| `id` | string | no | ExternalID of the contact |
| `cid` | string | no | CID of the contact |

## Response

```json
{
  "success": true,
  "data": [
    {
      "status": 1,
      "statusMsg": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `status` | number |  |
| `statusMsg` | string |  |

## Native endpoint

Through the native eTermin API, this operation is `DELETE /api/contact` (base URL `https://www.etermin.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-contact.md) for the provider-specific parameters and requirements.

