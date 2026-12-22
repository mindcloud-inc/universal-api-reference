# SAP ERP (S/4HANA): List Business Partner Employment Records

Retrieves employment records for a business partner from SAP ERP (S/4HANA).

```
POST https://connect.mindcloud.co/v2/universal/apps/sAPERPS4HANA/actions/list-business-partner-employment-records/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SAP ERP (S/4HANA) `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sAPERPS4HANA/actions/list-business-partner-employment-records/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sAPERPS4HANA/actions/list-business-partner-employment-records/run', {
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
      "BPEmploymentEndDate": "2026-05-07T12:00:00.000Z",
      "BPEmploymentStartDate": "2026-05-07T12:00:00.000Z",
      "BPEmploymentStatus": "string",
      "BusinessPartner": "string",
      "BusinessPartnerEmployerName": "Ava Chen",
      "BusinessPartnerOccupationGroup": "string",
      "BusPartEmplrIndstryCode": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `BPEmploymentEndDate` | date |  |
| `BPEmploymentStartDate` | date |  |
| `BPEmploymentStatus` | string |  |
| `BusinessPartner` | string |  |
| `BusinessPartnerEmployerName` | string |  |
| `BusinessPartnerOccupationGroup` | string |  |
| `BusPartEmplrIndstryCode` | string |  |

## Native endpoint

Through the native SAP ERP (S/4HANA) API, this operation is `GET /A_BusinessPartner('{{businessPartner}}')/to_BPEmployment` (base URL `https://sandbox.api.sap.com/s4hanacloud/sap/opu/odata/sap/API_BUSINESS_PARTNER`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-business-partner-employment-records.md) for the provider-specific parameters and requirements.

