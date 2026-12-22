# US Congress CRS: Get CRS Report

Retrieves a CRS report from US Congress CRS.

```
POST https://connect.mindcloud.co/v2/universal/apps/uSCongressCRS/actions/get-crs-report/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a US Congress CRS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uSCongressCRS/actions/get-crs-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "reportNumber": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uSCongressCRS/actions/get-crs-report/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "reportNumber": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `reportNumber` | string | yes | CRS report ID or number, such as R47175 or IF13211. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "CRSReport": {},
      "request": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `CRSReport` | object | Detailed CRS report metadata returned by Congress.gov. |
| `request` | object | Request metadata returned by Congress.gov. |

## Native endpoint

Through the native US Congress CRS API, this operation is `GET /crsreport/:reportNumber` (base URL `https://api.congress.gov/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-crs-report.md) for the provider-specific parameters and requirements.

