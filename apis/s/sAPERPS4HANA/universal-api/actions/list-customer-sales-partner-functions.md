# SAP ERP (S/4HANA): List Customer Sales Partner Functions

Retrieves customer sales partner functions from SAP ERP (S/4HANA).

```
POST https://connect.mindcloud.co/v2/universal/apps/sAPERPS4HANA/actions/list-customer-sales-partner-functions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SAP ERP (S/4HANA) `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sAPERPS4HANA/actions/list-customer-sales-partner-functions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sAPERPS4HANA/actions/list-customer-sales-partner-functions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `top` | number | no | Maximum number of customer sales partner functions to return. Default: `10`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `skip` | number | no | Number of customer sales partner functions to skip before returning results. Default: `0`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bpCustomerNumber": "string",
      "customer": "string",
      "defaultPartner": true,
      "distributionChannel": "string",
      "division": "string",
      "partnerCounter": "string",
      "partnerFunction": "string",
      "salesOrganization": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bpCustomerNumber` | string | Business partner customer number. |
| `customer` | string | Customer identifier. |
| `defaultPartner` | boolean | Whether this is the default partner. |
| `distributionChannel` | string | Distribution channel. |
| `division` | string | Division. |
| `partnerCounter` | string | Partner counter. |
| `partnerFunction` | string | Partner function. |
| `salesOrganization` | string | Sales organization. |

## Native endpoint

Through the native SAP ERP (S/4HANA) API, this operation is `GET /A_CustSalesPartnerFunc` (base URL `https://sandbox.api.sap.com/s4hanacloud/sap/opu/odata/sap/API_BUSINESS_PARTNER`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-customer-sales-partner-functions.md) for the provider-specific parameters and requirements.

