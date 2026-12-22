# Zoho Creator: Publish Get Records

Retrieves published records from a Zoho Creator report.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoCreator/actions/publish-get-records/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Creator `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoCreator/actions/publish-get-records/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountOwnerName": "Ava Chen",
    "appLinkName": "https://example.com",
    "privateLink": "https://example.com",
    "reportLinkName": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoCreator/actions/publish-get-records/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accountOwnerName": "Ava Chen",
      "appLinkName": "https://example.com",
      "privateLink": "https://example.com",
      "reportLinkName": "https://example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accountOwnerName` | string | yes | Zoho Creator account owner name. |
| `appLinkName` | string | yes | Zoho Creator app link name. |
| `criteria` | string | no | Zoho Creator criteria expression used to filter records. |
| `fieldConfig` | string | no | Response field configuration mode. |
| `fields[]` | array<string> | no | Fields to include in the response. |
| `from` | number | no | Starting record offset. |
| `limit` | number | no | Maximum number of records to return. |
| `maxRecords` | number | no | Upper bound on records returned by the query. |
| `privateLink` | string | yes | Zoho Creator publish API private link token. |
| `reportLinkName` | string | yes | Zoho Creator report link name. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": 1,
      "data": [
        {
          "id": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | number | Zoho Creator response code. |
| `data` | array<object> | Published records returned by the selected report. |
| `data[].id` | string | Identifier of a published record returned by the report. |

## Native endpoint

Through the native Zoho Creator API, this operation is `GET /publish/:account_owner_name/:app_link_name/report/:report_link_name` (base URL `https://www.zohoapis.com/creator/v2.1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/publish-get-records.md) for the provider-specific parameters and requirements.

