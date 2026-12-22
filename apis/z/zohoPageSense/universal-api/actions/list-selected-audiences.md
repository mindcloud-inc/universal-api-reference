# Zoho PageSense: List Selected Audiences

Retrieves selected audiences from Zoho PageSense.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoPageSense/actions/list-selected-audiences/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho PageSense `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoPageSense/actions/list-selected-audiences/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "portalName": "Ava Chen",
    "experimentLinkName": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoPageSense/actions/list-selected-audiences/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "portalName": "Ava Chen",
      "experimentLinkName": "https://example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `portalName` | string | yes | Portal identifier in the path. |
| `experimentLinkName` | string | yes | Experiment link name query parameter. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "audiences": [
        {
          "audienceConditionJson": {},
          "audienceDescription": "string",
          "audienceId": "string",
          "audienceIsSelected": true,
          "audienceLinkname": "https://example.com",
          "displayName": "Ava Chen",
          "success": true
        }
      ],
      "count": 1,
      "statusCode": "string",
      "statusString": "string",
      "timeTakenToProcessTheRequest": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `audiences[].audienceConditionJson` | object |  |
| `audiences[].audienceDescription` | string |  |
| `audiences[].audienceId` | string |  |
| `audiences[].audienceIsSelected` | boolean |  |
| `audiences[].audienceLinkname` | string |  |
| `audiences[].displayName` | string |  |
| `audiences[].success` | boolean |  |
| `count` | number |  |
| `statusCode` | string |  |
| `statusString` | string |  |
| `timeTakenToProcessTheRequest` | string |  |

## Native endpoint

Through the native Zoho PageSense API, this operation is `GET https://pagesense.zoho.com/pagesense/api/v1/portal/:portalName/audiences` (base URL `https://pagesense.zoho.com/pagesense/rest/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-selected-audiences.md) for the provider-specific parameters and requirements.

