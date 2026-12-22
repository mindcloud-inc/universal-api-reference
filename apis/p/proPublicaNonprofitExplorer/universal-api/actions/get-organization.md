# ProPublica Nonprofit Explorer: Get Organization

Retrieves an organization from ProPublica Nonprofit Explorer by EIN.

```
POST https://connect.mindcloud.co/v2/universal/apps/proPublicaNonprofitExplorer/actions/get-organization/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ProPublica Nonprofit Explorer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/proPublicaNonprofitExplorer/actions/get-organization/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ein": "142007220"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/proPublicaNonprofitExplorer/actions/get-organization/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ein": "142007220"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ein` | string | yes | Integer employer identification number for the organization, without a dash. Leading zeroes are trimmed by the API. Example: `142007220`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "api_version": 1,
      "data_source": "string",
      "filings_with_data": [
        {}
      ],
      "filings_without_data": [
        {}
      ],
      "organization": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `api_version` | number | Nonprofit Explorer API version. |
| `data_source` | string | Source citation returned by the API. |
| `filings_with_data` | array<object> | Form 990 filings with extracted data. |
| `filings_without_data` | array<object> | Filing records that only include tax period, PDF URL, and form type. |
| `organization` | object | Profile data for the nonprofit organization. |

## Native endpoint

Through the native ProPublica Nonprofit Explorer API, this operation is `GET /organizations/{{ein}}.json` (base URL `https://projects.propublica.org/nonprofits/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-organization.md) for the provider-specific parameters and requirements.

