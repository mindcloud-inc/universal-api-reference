# MyHR: List Company Assets



```
POST https://connect.mindcloud.co/v2/universal/apps/myHR/actions/list-company-assets/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MyHR `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/myHR/actions/list-company-assets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/myHR/actions/list-company-assets/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "companyAssetCategory": {
        "dateCreation": "string",
        "dateLastAction": "string",
        "label": "string",
        "object": "string",
        "pid": "string"
      },
      "dateCreation": "string",
      "dateLastAction": "string",
      "expirationDate": "string",
      "identifier": "string",
      "label": "string",
      "object": "string",
      "pid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `companyAssetCategory.dateCreation` | string |  |
| `companyAssetCategory.dateLastAction` | string |  |
| `companyAssetCategory.label` | string |  |
| `companyAssetCategory.object` | string |  |
| `companyAssetCategory.pid` | string |  |
| `dateCreation` | string |  |
| `dateLastAction` | string |  |
| `expirationDate` | string |  |
| `identifier` | string |  |
| `label` | string |  |
| `object` | string |  |
| `pid` | string |  |

## Native endpoint

Through the native MyHR API, this operation is `GET /company_assets` (base URL `https://mindcloud.myhr.lu/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-company-assets.md) for the provider-specific parameters and requirements.

