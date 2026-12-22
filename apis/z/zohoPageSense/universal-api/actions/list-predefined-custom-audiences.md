# Zoho PageSense: List Predefined & Custom Audiences

Retrieves predefined and custom audiences from Zoho PageSense.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoPageSense/actions/list-predefined-custom-audiences/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho PageSense `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoPageSense/actions/list-predefined-custom-audiences/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "portalName": "Ava Chen",
    "experimentLinkName": "https://example.com",
    "projectLinkName": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoPageSense/actions/list-predefined-custom-audiences/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "portalName": "Ava Chen",
      "experimentLinkName": "https://example.com",
      "projectLinkName": "https://example.com"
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
| `projectLinkName` | string | yes | Project link name query parameter. |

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
          "audienceIsPreset": true,
          "audienceIsSelected": true,
          "audienceLinkname": "https://example.com",
          "displayName": "Ava Chen",
          "experimentInvolved": 1,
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
| `audiences[].audienceConditionJson` | object | Audience condition definition. |
| `audiences[].audienceDescription` | string | Audience description. |
| `audiences[].audienceId` | string | Audience identifier. |
| `audiences[].audienceIsPreset` | boolean | Whether the audience is predefined. |
| `audiences[].audienceIsSelected` | boolean | Whether the audience is selected for the experiment. |
| `audiences[].audienceLinkname` | string | Machine-safe audience slug. |
| `audiences[].displayName` | string | Audience display name. |
| `audiences[].experimentInvolved` | number | Experiment usage count when present. |
| `audiences[].success` | boolean | Whether the audience entry was processed successfully. |
| `count` | number | Number of audiences returned. |
| `statusCode` | string | Zoho API status code. |
| `statusString` | string | Human-readable status message. |
| `timeTakenToProcessTheRequest` | string | Server processing time. |

## Native endpoint

Through the native Zoho PageSense API, this operation is `GET https://pagesense.zoho.com/pagesense/api/v1/portal/:portalName/audiences` (base URL `https://pagesense.zoho.com/pagesense/rest/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-predefined-custom-audiences.md) for the provider-specific parameters and requirements.

