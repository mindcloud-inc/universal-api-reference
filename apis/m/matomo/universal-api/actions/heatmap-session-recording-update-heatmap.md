# Matomo: HeatmapSessionRecording update Heatmap



```
POST https://connect.mindcloud.co/v2/universal/apps/matomo/actions/heatmap-session-recording-update-heatmap/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Matomo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/matomo/actions/heatmap-session-recording-update-heatmap/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "idSite": "1",
    "idSiteHsr": 1,
    "name": "Ava Chen",
    "matchPageRules": true
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/matomo/actions/heatmap-session-recording-update-heatmap/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "idSite": "1",
      "idSiteHsr": 1,
      "name": "Ava Chen",
      "matchPageRules": true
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
| `idSiteHsr` | number | yes | Matomo API parameter. |
| `name` | string | yes | Matomo API parameter. |
| `matchPageRules` | boolean | yes | Matomo API parameter. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sampleLimit` | string | no | Matomo API parameter. Default: `1000`. |
| `sampleRate` | string | no | Matomo API parameter. Default: `5`. |
| `excludedElements` | string | no | Matomo API parameter. |
| `screenshotUrl` | string | no | Matomo API parameter. |
| `breakpointMobile` | string | no | Matomo API parameter. |
| `breakpointTablet` | string | no | Matomo API parameter. |
| `captureDomManually` | string | no | Matomo API parameter. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "label": "string",
      "nb_actions": 1,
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
| `nb_visits` | number | Visits |
| `result` | string | Operation result |
| `value` | string | Matomo response value |

## Native endpoint

Through the native Matomo API, this operation is `POST /index.php` (base URL `https://mindcloud.matomo.cloud`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/heatmap-session-recording-update-heatmap.md) for the provider-specific parameters and requirements.

