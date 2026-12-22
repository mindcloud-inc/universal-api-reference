# Zoho Creator: Publish Get Record by ID

Retrieves a specific published Zoho Creator record by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoCreator/actions/publish-get-record-by-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Creator `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoCreator/actions/publish-get-record-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountOwnerName": "Ava Chen",
    "appLinkName": "https://example.com",
    "privateLink": "https://example.com",
    "recordId": "string",
    "reportLinkName": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoCreator/actions/publish-get-record-by-id/run', {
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
      "recordId": "string",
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
| `fieldConfig` | string | no | Response field configuration mode. |
| `fields[]` | array<string> | no | Fields to include in the response. |
| `privateLink` | string | yes | Zoho Creator publish API private link token. |
| `recordId` | string | yes | Zoho Creator record ID. |
| `reportLinkName` | string | yes | Zoho Creator report link name. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": 1,
      "data": {
        "id": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | number | Zoho Creator response code. |
| `data` | object | Published record detail payload returned by Zoho Creator. |
| `data.id` | string | Identifier of the published record. |

## Native endpoint

Through the native Zoho Creator API, this operation is `GET /publish/:account_owner_name/:app_link_name/report/:report_link_name/:record_ID` (base URL `https://www.zohoapis.com/creator/v2.1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/publish-get-record-by-id.md) for the provider-specific parameters and requirements.

