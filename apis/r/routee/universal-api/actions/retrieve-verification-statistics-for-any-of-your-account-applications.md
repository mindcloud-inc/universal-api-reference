# Routee: Retrieve Verification Statistics for any of your account applications

Retrieves verification statistics for any of your account applications from Routee.

```
POST https://connect.mindcloud.co/v2/universal/apps/routee/actions/retrieve-verification-statistics-for-any-of-your-account-applications/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Routee `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/routee/actions/retrieve-verification-statistics-for-any-of-your-account-applications/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "appId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/routee/actions/retrieve-verification-statistics-for-any-of-your-account-applications/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "appId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `appId` | string | yes | Your application id |

## Response

```json
{
  "success": true,
  "data": [
    {
      "applicationId": "string",
      "perCountry": {
        "GR": {
          "Cancelled": 1,
          "Expired": 1,
          "Failed": 1,
          "Pending": 1,
          "Verified": 1
        }
      },
      "total": "string",
      "totals": {
        "Cancelled": 1,
        "Expired": 1,
        "Failed": 1,
        "Pending": 1,
        "Verified": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `applicationId` | string |  |
| `perCountry` | object |  |
| `perCountry.GR` | object |  |
| `perCountry.GR.Cancelled` | number |  |
| `perCountry.GR.Expired` | number |  |
| `perCountry.GR.Failed` | number |  |
| `perCountry.GR.Pending` | number |  |
| `perCountry.GR.Verified` | number |  |
| `total` | string |  |
| `totals` | object |  |
| `totals.Cancelled` | number |  |
| `totals.Expired` | number |  |
| `totals.Failed` | number |  |
| `totals.Pending` | number |  |
| `totals.Verified` | number |  |

## Native endpoint

Through the native Routee API, this operation is `GET /2step/reports/applications/:appId` (base URL `https://connect.routee.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-verification-statistics-for-any-of-your-account-applications.md) for the provider-specific parameters and requirements.

