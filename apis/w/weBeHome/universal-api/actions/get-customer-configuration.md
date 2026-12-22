# WeBeHome: Get Customer Configuration



```
POST https://connect.mindcloud.co/v2/universal/apps/weBeHome/actions/get-customer-configuration/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WeBeHome `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/weBeHome/actions/get-customer-configuration/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "HtmlTable": "no",
    "Heading": "Yes"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/weBeHome/actions/get-customer-configuration/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "HtmlTable": "no",
      "Heading": "Yes"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `HtmlTable` | string | yes | Return format. Defaults to plain delimited text when omitted. One of: `0`, `1`. Default: `no`. |
| `Heading` | string | yes | Include column headings. Defaults to Yes when omitted. One of: `0`, `1`. Default: `Yes`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "BUID": 1,
      "CDT": "string",
      "CID": 1,
      "CN": "string",
      "CoID": 1,
      "CRDT": "string",
      "DDT": "string",
      "DESCR": "string",
      "LID": 1,
      "RIP": "string",
      "TZ": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `BUID` | number |  |
| `CDT` | string |  |
| `CID` | number |  |
| `CN` | string |  |
| `CoID` | number |  |
| `CRDT` | string |  |
| `DDT` | string |  |
| `DESCR` | string |  |
| `LID` | number |  |
| `RIP` | string |  |
| `TZ` | number |  |

## Native endpoint

Through the native WeBeHome API, this operation is `GET WebAPI.aspx` (base URL `https://webehome.com/API`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-customer-configuration.md) for the provider-specific parameters and requirements.

