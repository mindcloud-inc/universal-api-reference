# Finnish BIS: Get Code List Description

Retrieves code list details from Finnish BIS.

```
POST https://connect.mindcloud.co/v2/universal/apps/finnishBIS/actions/get-code-list-description/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Finnish BIS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/finnishBIS/actions/get-code-list-description/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "code": "YRMU",
    "lang": "en"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/finnishBIS/actions/get-code-list-description/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "code": "YRMU",
      "lang": "en"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `code` | list<string> | yes | PRH code list identifier to retrieve. One of: `KIELI`, `KONK`, `REK`, `REK_KDI`, `SANE`, `SELTILA`, `SELTILA,SANE,KONK`, `STATUS3`, `TLAHDE`, `TLAJI`, `TOIMI`, `TOIMI2`, `TOIMI3`, `TOIMI4`, `VIRANOM`, `YRMU`. Default: `YRMU`. |
| `lang` | list<string> | yes | Language code for the code list description. One of: `en`, `fi`, `sv`. Default: `en`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "response": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `response` | string | Plain-text tab-separated code-list description returned by PRH. |

## Native endpoint

Through the native Finnish BIS API, this operation is `GET /description` (base URL `https://avoindata.prh.fi/opendata-ytj-api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-code-list-description.md) for the provider-specific parameters and requirements.

