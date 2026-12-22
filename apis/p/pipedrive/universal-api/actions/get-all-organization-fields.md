# Pipedrive: Get All Organization Fields



```
POST https://connect.mindcloud.co/v2/universal/apps/pipedrive/actions/get-all-organization-fields/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pipedrive `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pipedrive/actions/get-all-organization-fields/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pipedrive/actions/get-all-organization-fields/run', {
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
      "fieldCode": "string",
      "fieldName": "Ava Chen",
      "fieldType": "string",
      "isCustomField": true,
      "isOptionalResponseField": true,
      "options": {},
      "subfields": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `fieldCode` | string |  |
| `fieldName` | string |  |
| `fieldType` | string |  |
| `isCustomField` | boolean |  |
| `isOptionalResponseField` | boolean |  |
| `options` | object |  |
| `subfields` | object |  |

## Native endpoint

Through the native Pipedrive API, this operation is `GET v2/organizationFields` (base URL `{{credentials.accessTokenRequest.api_domain}}/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-all-organization-fields.md) for the provider-specific parameters and requirements.

