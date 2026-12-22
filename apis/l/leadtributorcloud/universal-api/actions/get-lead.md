# leadtributor.cloud: Get Lead

Retrieves a lead from leadtributor.cloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/leadtributorcloud/actions/get-lead/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a leadtributor.cloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leadtributorcloud/actions/get-lead/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "leadId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/leadtributorcloud/actions/get-lead/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "leadId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `leadId` | string | yes | ID of the lead to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "interest": {
        "fieldOrder": [
          "string"
        ],
        "fields": {},
        "required": [
          "string"
        ]
      },
      "prospect": {
        "fieldOrder": [
          "string"
        ],
        "fields": {},
        "required": [
          "string"
        ]
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `interest.fieldOrder` | array<string> | Display order of interest fields. |
| `interest.fields` | object | Interest field definitions and values. |
| `interest.required` | array<string> | Required interest field keys. |
| `prospect.fieldOrder` | array<string> | Display order of prospect fields. |
| `prospect.fields` | object | Prospect field definitions and values. |
| `prospect.required` | array<string> | Required prospect field keys. |

## Native endpoint

Through the native leadtributor.cloud API, this operation is `GET /leads/:leadId` (base URL `https://api.leadtributor.cloud`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-lead.md) for the provider-specific parameters and requirements.

