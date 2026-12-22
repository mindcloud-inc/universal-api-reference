# SAP ERP (S/4HANA): List Business Partners

Retrieves business partners from SAP ERP (S/4HANA).

```
POST https://connect.mindcloud.co/v2/universal/apps/sAPERPS4HANA/actions/list-business-partners/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SAP ERP (S/4HANA) `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sAPERPS4HANA/actions/list-business-partners/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sAPERPS4HANA/actions/list-business-partners/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `top` | number | no | Maximum number of business partners to return for the list request. Default: `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "businessPartner": "string",
      "businessPartnerCategory": "string",
      "businessPartnerFullName": "Ava Chen",
      "businessPartnerGrouping": "string",
      "businessPartnerName": "Ava Chen",
      "businessPartnerUUID": "string",
      "createdByUser": "string",
      "creationDate": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `businessPartner` | string | Business partner identifier. |
| `businessPartnerCategory` | string | Business partner category code. |
| `businessPartnerFullName` | string | Full business partner name. |
| `businessPartnerGrouping` | string | Business partner grouping. |
| `businessPartnerName` | string | Business partner display name. |
| `businessPartnerUUID` | string | Business partner UUID. |
| `createdByUser` | string | User who created the business partner. |
| `creationDate` | date | Creation date. |

## Native endpoint

Through the native SAP ERP (S/4HANA) API, this operation is `GET /A_BusinessPartner` (base URL `https://sandbox.api.sap.com/s4hanacloud/sap/opu/odata/sap/API_BUSINESS_PARTNER`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-business-partners.md) for the provider-specific parameters and requirements.

