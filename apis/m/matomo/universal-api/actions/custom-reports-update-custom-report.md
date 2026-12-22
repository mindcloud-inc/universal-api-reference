# Matomo: CustomReports update Custom Report



```
POST https://connect.mindcloud.co/v2/universal/apps/matomo/actions/custom-reports-update-custom-report/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Matomo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/matomo/actions/custom-reports-update-custom-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "idSite": "1",
    "idCustomReport": "string",
    "name": "Ava Chen",
    "reportType": "string",
    "metricIds": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/matomo/actions/custom-reports-update-custom-report/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "idSite": "1",
      "idCustomReport": "string",
      "name": "Ava Chen",
      "reportType": "string",
      "metricIds": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `idSite` | number | yes | Matomo API parameter. Default: `1`. |
| `idCustomReport` | string | yes | Matomo API parameter. |
| `name` | string | yes | Matomo API parameter. |
| `reportType` | string | yes | Matomo API parameter. |
| `metricIds` | string | yes | Matomo API parameter. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `categoryId` | string | no | Matomo API parameter. |
| `dimensionIds` | string | no | Matomo API parameter. Default: `Array`. |
| `subcategoryId` | string | no | Matomo API parameter. |
| `description` | string | no | Matomo API parameter. |
| `segmentFilter` | string | no | Matomo API parameter. |
| `subCategoryReportIds` | string | no | Matomo API parameter. Default: `Array`. |
| `multipleIdSites` | string | no | Matomo API parameter. Default: `Array`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "label": "string",
      "nb_actions": 1,
      "nb_uniq_visitors": 1,
      "nb_visits": 1,
      "result": "string",
      "value": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `label` | string | Matomo response label |
| `nb_actions` | number | Actions |
| `nb_uniq_visitors` | number | Unique visitors |
| `nb_visits` | number | Visits |
| `result` | string | Operation result |
| `value` | string | Matomo response value |

## Native endpoint

Through the native Matomo API, this operation is `POST /index.php` (base URL `https://mindcloud.matomo.cloud`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/custom-reports-update-custom-report.md) for the provider-specific parameters and requirements.

