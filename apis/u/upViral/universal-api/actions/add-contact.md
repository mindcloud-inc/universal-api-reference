# UpViral: Add Contact

Creates a new contact in UpViral.

```
POST https://connect.mindcloud.co/v2/universal/apps/upViral/actions/add-contact/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a UpViral `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/upViral/actions/add-contact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "campaign_id": "string",
    "email": "ava@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/upViral/actions/add-contact/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "campaign_id": "string",
      "email": "ava@example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `campaign_id` | string | yes | The UpViral campaign ID that will receive the contact. |
| `email` | string | yes | The contact email address. |
| `name` | string | no | The contact name. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ip_address` | string | no | The contact IP address. |
| `referral_code` | string | no | The referrer code from the end of a referral URL. |
| `custom_fields` | object | no | Custom field values keyed by the campaign's custom field names. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native UpViral API returns.

## Native endpoint

Through the native UpViral API, this operation is `POST /` (base URL `https://app.upviral.com/api/v1/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/add-contact.md) for the provider-specific parameters and requirements.

