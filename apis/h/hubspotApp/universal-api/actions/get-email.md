# HubSpot: Get Email

Retrieves an email activity from HubSpot by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/hubspotApp/actions/get-email/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HubSpot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hubspotApp/actions/get-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "emailId": "123456789"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hubspotApp/actions/get-email/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "emailId": "123456789"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `emailId` | string | yes | The email record ID or unique property value when used with idProperty. Example: `123456789`. |
| `properties[]` | array<string> | no | A list of properties to return. Example: `hs_email_subject`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `propertiesWithHistory[]` | array<string> | no | A list of properties to return with history. Example: `hs_email_subject`. |
| `associations[]` | array<string> | no | A list of associated object types to retrieve. Example: `contact`. |
| `idProperty` | string | no | The name of a unique property to use instead of the record ID. Example: `hs_object_id`. |
| `archived` | boolean | no | Whether to include archived records. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "archived": true,
      "associations": {},
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "properties": {},
      "propertiesWithHistory": {},
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archived` | boolean | Whether the email is archived. |
| `associations` | object | Associated object IDs returned when requested. |
| `createdAt` | date | When the email was created. |
| `id` | string | The email record ID. |
| `properties` | object | The returned email properties. |
| `propertiesWithHistory` | object | Returned email properties with history when requested. |
| `updatedAt` | date | When the email was last updated. |

## Native endpoint

Through the native HubSpot API, this operation is `GET crm/v3/objects/emails/:emailId` (base URL `https://api.hubapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-email.md) for the provider-specific parameters and requirements.

