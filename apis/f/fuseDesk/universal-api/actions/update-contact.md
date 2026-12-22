# FuseDesk: Update Contact

Updates an existing contact in FuseDesk.

```
POST https://connect.mindcloud.co/v2/universal/apps/fuseDesk/actions/update-contact/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a FuseDesk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fuseDesk/actions/update-contact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "contactId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fuseDesk/actions/update-contact/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "contactId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `cityBilling` | string | no | Billing city. |
| `company` | string | no | Company name. |
| `contactId` | string | yes | The FuseDesk contact ID or UUID. |
| `countryBilling` | string | no | Billing country. |
| `emailAddress` | string | no | Primary email address. |
| `emailAddress2` | string | no | Secondary email address. |
| `emailAddress3` | string | no | Tertiary email address. |
| `firstName` | string | no | Contact first name. |
| `lastName` | string | no | Contact last name. |
| `phone1` | string | no | Primary phone number. |
| `phone2` | string | no | Secondary phone number. |
| `phoneExt1` | string | no | Primary phone extension. |
| `phoneExt2` | string | no | Secondary phone extension. |
| `postalBilling` | string | no | Billing postal code. |
| `stateBilling` | string | no | Billing state or region. |
| `street1Billing` | string | no | Billing street address line 1. |
| `street2Billing` | string | no | Billing street address line 2. |
| `timeZone` | string | no | Time zone identifier. |
| `website` | string | no | Website URL. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native FuseDesk API returns.

## Native endpoint

Through the native FuseDesk API, this operation is `POST /api/v2/contacts/:contactId` (base URL `https://{{credentials.appName}}.fusedesk.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-contact.md) for the provider-specific parameters and requirements.

