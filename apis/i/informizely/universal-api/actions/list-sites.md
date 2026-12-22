# Informizely: List Sites



```
POST https://connect.mindcloud.co/v2/universal/apps/informizely/actions/list-sites/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Informizely `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/informizely/actions/list-sites/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/informizely/actions/list-sites/run', {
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
| `includeSurveyData` | boolean | no | Set to false to exclude survey metadata from each site result. Default: `true`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Domain": "string",
      "Id": "string",
      "Surveys": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Domain` | string | The site domain. |
| `Id` | string | The Informizely site ID. |
| `Surveys` | array<object> | The surveys attached to the site when includeSurveyData is true. |

## Native endpoint

Through the native Informizely API, this operation is `GET /sites` (base URL `https://api.informizely.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-sites.md) for the provider-specific parameters and requirements.

