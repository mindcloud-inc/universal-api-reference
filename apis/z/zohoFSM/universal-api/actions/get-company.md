# Zoho FSM: Get Company

Retrieves company details from Zoho FSM.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoFSM/actions/get-company/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho FSM `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoFSM/actions/get-company/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "recordId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoFSM/actions/get-company/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "recordId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `recordId` | string | yes | The Zoho FSM record ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "$currency_symbol": "string",
      "$editable": true,
      "$inactive": true,
      "$permissions": {
        "delete": true,
        "edit": true,
        "read": true
      },
      "Billing_Address": {
        "Address_Name": "Ava Chen",
        "City": "string",
        "Country": "string",
        "id": "string",
        "name": "Ava Chen",
        "State": "string",
        "Street_1": "string",
        "Street_2": "string",
        "Zip_Code": "string"
      },
      "Company_Name": "Ava Chen",
      "Company_Type": "string",
      "Config": "string",
      "Created_By": {
        "email": "ava@example.com",
        "id": "string",
        "name": "Ava Chen"
      },
      "Created_Time": "2026-05-07T12:00:00.000Z",
      "Currency": "string",
      "Email": "ava@example.com",
      "Exchange_Rate": 1,
      "Fax": "string",
      "id": "string",
      "Modified_By": {
        "email": "ava@example.com",
        "id": "string",
        "name": "Ava Chen"
      },
      "Modified_Time": "2026-05-07T12:00:00.000Z",
      "Owner": {
        "email": "ava@example.com",
        "id": "string",
        "name": "Ava Chen"
      },
      "Phone": "string",
      "Service_Address": {
        "Address_Name": "Ava Chen",
        "City": "string",
        "Country": "string",
        "id": "string",
        "name": "Ava Chen",
        "State": "string",
        "Street_1": "string",
        "Street_2": "string",
        "Zip_Code": "string"
      },
      "Tax": {
        "Taxable": true
      },
      "Website": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `$currency_symbol` | string |  |
| `$editable` | boolean |  |
| `$inactive` | boolean |  |
| `$permissions.delete` | boolean |  |
| `$permissions.edit` | boolean |  |
| `$permissions.read` | boolean |  |
| `Billing_Address.Address_Name` | string |  |
| `Billing_Address.City` | string |  |
| `Billing_Address.Country` | string |  |
| `Billing_Address.id` | string |  |
| `Billing_Address.name` | string |  |
| `Billing_Address.State` | string |  |
| `Billing_Address.Street_1` | string |  |
| `Billing_Address.Street_2` | string |  |
| `Billing_Address.Zip_Code` | string |  |
| `Company_Name` | string |  |
| `Company_Type` | string |  |
| `Config` | string |  |
| `Created_By.email` | string |  |
| `Created_By.id` | string |  |
| `Created_By.name` | string |  |
| `Created_Time` | date |  |
| `Currency` | string |  |
| `Email` | string |  |
| `Exchange_Rate` | number |  |
| `Fax` | string |  |
| `id` | string |  |
| `Modified_By.email` | string |  |
| `Modified_By.id` | string |  |
| `Modified_By.name` | string |  |
| `Modified_Time` | date |  |
| `Owner.email` | string |  |
| `Owner.id` | string |  |
| `Owner.name` | string |  |
| `Phone` | string |  |
| `Service_Address.Address_Name` | string |  |
| `Service_Address.City` | string |  |
| `Service_Address.Country` | string |  |
| `Service_Address.id` | string |  |
| `Service_Address.name` | string |  |
| `Service_Address.State` | string |  |
| `Service_Address.Street_1` | string |  |
| `Service_Address.Street_2` | string |  |
| `Service_Address.Zip_Code` | string |  |
| `Tax.Taxable` | boolean |  |
| `Website` | string |  |

## Native endpoint

Through the native Zoho FSM API, this operation is `GET /Companies/:recordId` (base URL `{{credentials.accessTokenRequest.api_domain}}/fsm/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-company.md) for the provider-specific parameters and requirements.

