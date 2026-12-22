# Matomo: SitesManager get Javascript Tag



```
POST https://connect.mindcloud.co/v2/universal/apps/matomo/actions/sites-manager-get-javascript-tag/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Matomo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/matomo/actions/sites-manager-get-javascript-tag/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "idSite": "1"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/matomo/actions/sites-manager-get-javascript-tag/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "idSite": "1"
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

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `piwikUrl` | string | no | Matomo API parameter. |
| `mergeSubdomains` | string | no | Matomo API parameter. Default: `false`. |
| `groupPageTitlesByDomain` | string | no | Matomo API parameter. Default: `false`. |
| `mergeAliasUrls` | string | no | Matomo API parameter. Default: `false`. |
| `visitorCustomVariables` | string | no | Matomo API parameter. Default: `Array`. |
| `pageCustomVariables` | string | no | Matomo API parameter. Default: `Array`. |
| `customCampaignNameQueryParam` | string | no | Matomo API parameter. |
| `customCampaignKeywordParam` | string | no | Matomo API parameter. |
| `doNotTrack` | string | no | Matomo API parameter. Default: `false`. |
| `disableCookies` | string | no | Matomo API parameter. Default: `false`. |
| `trackNoScript` | string | no | Matomo API parameter. Default: `false`. |
| `crossDomain` | string | no | Matomo API parameter. Default: `false`. |
| `forceMatomoEndpoint` | boolean | no | Matomo API parameter. Default: `false`. |
| `excludedQueryParams` | string | no | Matomo API parameter. |
| `excludedReferrers` | string | no | Matomo API parameter. |
| `disableCampaignParameters` | string | no | Matomo API parameter. Default: `false`. |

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

Through the native Matomo API, this operation is `POST /index.php` (base URL `https://mindcloud.matomo.cloud`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/sites-manager-get-javascript-tag.md) for the provider-specific parameters and requirements.

