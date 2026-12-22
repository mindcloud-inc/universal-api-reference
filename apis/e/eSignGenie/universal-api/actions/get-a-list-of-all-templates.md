# eSign Genie: Get a List of All Templates

Retrieves templates from eSign Genie.

```
POST https://connect.mindcloud.co/v2/universal/apps/eSignGenie/actions/get-a-list-of-all-templates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a eSign Genie `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eSignGenie/actions/get-a-list-of-all-templates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eSignGenie/actions/get-a-list-of-all-templates/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `templateId` | number | no | Optional template ID filter supported by the Foxit example request. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "result": "string",
      "templatesList": [
        {
          "companyId": 1,
          "editable": true,
          "numberOfParties": 1,
          "shareAll": true,
          "templateId": 1,
          "templateName": "Ava Chen",
          "templateType": "string"
        }
      ],
      "totalTemplates": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `result` | string |  |
| `templatesList[].companyId` | number |  |
| `templatesList[].editable` | boolean |  |
| `templatesList[].numberOfParties` | number |  |
| `templatesList[].shareAll` | boolean |  |
| `templatesList[].templateId` | number |  |
| `templatesList[].templateName` | string |  |
| `templatesList[].templateType` | string |  |
| `totalTemplates` | number |  |

## Native endpoint

Through the native eSign Genie API, this operation is `GET /templates/list` (base URL `https://na1.foxitesign.foxit.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-a-list-of-all-templates.md) for the provider-specific parameters and requirements.

