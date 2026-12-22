# Zoho CRM: Convert Lead

Converts a lead into CRM records in Zoho CRM.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoCRM/actions/convert-lead/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho CRM `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoCRM/actions/convert-lead/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "recordId": "7323083000000731821"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoCRM/actions/convert-lead/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "recordId": "7323083000000731821"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `recordId` | string | yes | Lead record ID to convert. Example: `7323083000000731821`. |
| `data[]` | array | no |  |
| `data[].Accounts` | object | no |  |
| `data[].Contacts` | object | no |  |
| `data[].move_attachments_to` | object | no |  |
| `data[].assign_to` | object | no |  |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `data[].Accounts.id` | string | no | Existing account ID to associate during conversion. Example: `7323083000000098001`. |
| `data[].assign_to.id` | string | no | User ID for the converted record owner. Example: `7323083000000097001`. |
| `data[].Contacts.id` | string | no | Existing contact ID to associate during conversion. Example: `7323083000000099001`. |
| `data[].move_attachments_to.apiName` | list | no | Module that should receive converted lead attachments. One of: `Accounts`, `Contacts`, `Deals`. Example: `Contacts`. |
| `data[].notifyLeadOwner` | boolean | no | Notify the lead owner about the conversion. |
| `data[].notifyNewEntityOwner` | boolean | no | Notify the owner of the newly created record. |
| `data[].overwrite` | boolean | no | Overwrite existing mapped values during conversion. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": "string",
      "details": {
        "accounts": {
          "id": "string",
          "name": "Ava Chen"
        },
        "contacts": {
          "id": "string",
          "name": "Ava Chen"
        },
        "deals": {
          "id": "string",
          "name": "Ava Chen"
        }
      },
      "message": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | string | Zoho conversion result code. |
| `details.accounts.id` | string | Converted account record ID. |
| `details.accounts.name` | string | Converted account record name. |
| `details.contacts.id` | string | Converted contact record ID. |
| `details.contacts.name` | string | Converted contact record name. |
| `details.deals.id` | string | Converted deal record ID when a deal is created. |
| `details.deals.name` | string | Converted deal record name when a deal is created. |
| `message` | string | Provider success or failure message. |
| `status` | string | Provider operation status. |

## Native endpoint

Through the native Zoho CRM API, this operation is `POST /Leads/:record_id/actions/convert` (base URL `{{credentials.accessTokenRequest.api_domain}}/crm/v8`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/convert-lead.md) for the provider-specific parameters and requirements.

