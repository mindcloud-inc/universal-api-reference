# SAP ERP (S/4HANA): List Address Independent Websites

Retrieves address-independent websites from SAP ERP (S/4HANA).

```
POST https://connect.mindcloud.co/v2/universal/apps/sAPERPS4HANA/actions/list-address-independent-websites/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SAP ERP (S/4HANA) `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sAPERPS4HANA/actions/list-address-independent-websites/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "businessPartner": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sAPERPS4HANA/actions/list-address-independent-websites/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "businessPartner": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `businessPartner` | string | yes | Business partner identifier such as 11. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "AddressID": "string",
      "BusinessPartner": "string",
      "IsDefaultURLAddress": true,
      "OrdinalNumber": "string",
      "Person": "string",
      "URLFieldLength": 1,
      "WebsiteURL": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `AddressID` | string |  |
| `BusinessPartner` | string |  |
| `IsDefaultURLAddress` | boolean |  |
| `OrdinalNumber` | string |  |
| `Person` | string |  |
| `URLFieldLength` | number |  |
| `WebsiteURL` | string |  |

## Native endpoint

Through the native SAP ERP (S/4HANA) API, this operation is `GET /A_BusinessPartner('{{businessPartner}}')/to_AddressIndependentWebsite` (base URL `https://sandbox.api.sap.com/s4hanacloud/sap/opu/odata/sap/API_BUSINESS_PARTNER`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-address-independent-websites.md) for the provider-specific parameters and requirements.

