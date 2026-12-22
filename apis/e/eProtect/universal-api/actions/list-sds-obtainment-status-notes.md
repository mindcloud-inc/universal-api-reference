# 3E Protect: List SDS Obtainment Status Notes



```
POST https://connect.mindcloud.co/v2/universal/apps/eProtect/actions/list-sds-obtainment-status-notes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a 3E Protect `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eProtect/actions/list-sds-obtainment-status-notes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "source": "string",
    "identifier": "string",
    "locale": "en",
    "country": "USA",
    "startDate": "YYYY-MM-DD"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eProtect/actions/list-sds-obtainment-status-notes/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "source": "string",
      "identifier": "string",
      "locale": "en",
      "country": "USA",
      "startDate": "YYYY-MM-DD"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `source` | string | yes | Exact, case-sensitive product identifier source name agreed with 3E. |
| `identifier` | string | yes | Your product identifier value for the selected source. |
| `locale` | string | yes | Two-letter language code, such as en. Use a language configured in List SDS Requirements. Example: `en`. |
| `country` | string | yes | Three-letter country code, such as USA. Use a country configured in List SDS Requirements. Example: `USA`. |
| `startDate` | date | yes | Include status changes since this date. Sent as YYYY-MM-DD. Example: `YYYY-MM-DD`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native 3E Protect API returns.

## Native endpoint

Through the native 3E Protect API, this operation is `GET /catalog-item-obtainment-status-notes/:source/:identifier/:locale/:country` (base URL `{{credentials.apiBaseUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-sds-obtainment-status-notes.md) for the provider-specific parameters and requirements.

