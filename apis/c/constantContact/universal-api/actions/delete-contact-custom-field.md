# Constant Contact: Delete Contact Custom Field

Deletes a contact custom field from Constant Contact.

```
POST https://connect.mindcloud.co/v2/universal/apps/constantContact/actions/delete-contact-custom-field/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Constant Contact `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/constantContact/actions/delete-contact-custom-field/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customFieldId": "04fe9a-a579-43c5-bb1a-58ed29bf0a6a"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/constantContact/actions/delete-contact-custom-field/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customFieldId": "04fe9a-a579-43c5-bb1a-58ed29bf0a6a"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customFieldId` | string | yes | The ID that uniquely identifies the custom field to delete. Example: `04fe9a-a579-43c5-bb1a-58ed29bf0a6a`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "customFieldId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `customFieldId` | string |  |

## Native endpoint

Through the native Constant Contact API, this operation is `DELETE /contact_custom_fields/:custom_field_id` (base URL `https://api.cc.email/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-contact-custom-field.md) for the provider-specific parameters and requirements.

