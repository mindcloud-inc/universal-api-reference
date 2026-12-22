# SAP ERP (S/4HANA): List Business Partner Address Phones

Retrieves business partner address phones from SAP ERP (S/4HANA).

```
POST https://connect.mindcloud.co/v2/universal/apps/sAPERPS4HANA/actions/list-business-partner-address-phones/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SAP ERP (S/4HANA) `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sAPERPS4HANA/actions/list-business-partner-address-phones/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "addressId": "string",
    "businessPartner": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sAPERPS4HANA/actions/list-business-partner-address-phones/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "addressId": "string",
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
| `addressId` | string | yes | Address identifier such as 27512. |
| `businessPartner` | string | yes | Business partner identifier such as 11. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "AddressCommunicationRemarkText": "string",
      "AddressID": "string",
      "DestinationLocationCountry": "string",
      "InternationalPhoneNumber": "string",
      "IsDefaultPhoneNumber": true,
      "OrdinalNumber": "string",
      "Person": "string",
      "PhoneNumber": "string",
      "PhoneNumberExtension": "string",
      "PhoneNumberType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `AddressCommunicationRemarkText` | string |  |
| `AddressID` | string |  |
| `DestinationLocationCountry` | string |  |
| `InternationalPhoneNumber` | string |  |
| `IsDefaultPhoneNumber` | boolean |  |
| `OrdinalNumber` | string |  |
| `Person` | string |  |
| `PhoneNumber` | string |  |
| `PhoneNumberExtension` | string |  |
| `PhoneNumberType` | string |  |

## Native endpoint

Through the native SAP ERP (S/4HANA) API, this operation is `GET /A_BusinessPartnerAddress(BusinessPartner='{{businessPartner}}',AddressID='{{addressId}}')/to_PhoneNumber` (base URL `https://sandbox.api.sap.com/s4hanacloud/sap/opu/odata/sap/API_BUSINESS_PARTNER`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-business-partner-address-phones.md) for the provider-specific parameters and requirements.

