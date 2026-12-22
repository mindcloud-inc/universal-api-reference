# SMASHSEND Email Marketing: Create Contact Property

Creates a new contact property in SMASHSEND.

```
POST https://connect.mindcloud.co/v2/universal/apps/sMASHSENDEmailMarketing/actions/create-contact-property/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SMASHSEND Email Marketing `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sMASHSENDEmailMarketing/actions/create-contact-property/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "displayName": "Ava Chen",
    "type": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sMASHSENDEmailMarketing/actions/create-contact-property/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "displayName": "Ava Chen",
      "type": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `description` | string | no | Optional description of the contact property. |
| `displayName` | string | yes | Human-readable name for the contact property. |
| `type` | string | yes | Property type such as STRING, TEXT, EMAIL, URL, PHONE, DATE, NUMBER, INTEGER, or BOOLEAN. |
| `typeConfig` | object | no | Optional type configuration object for the property. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native SMASHSEND Email Marketing API returns.

## Native endpoint

Through the native SMASHSEND Email Marketing API, this operation is `POST /v1/contact-properties` (base URL `https://api.smashsend.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-contact-property.md) for the provider-specific parameters and requirements.

