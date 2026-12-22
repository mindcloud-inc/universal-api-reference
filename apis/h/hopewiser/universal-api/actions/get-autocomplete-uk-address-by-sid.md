# Hopewiser: Get Autocomplete UK Address By SID



```
POST https://connect.mindcloud.co/v2/universal/apps/hopewiser/actions/get-autocomplete-uk-address-by-sid/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hopewiser `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hopewiser/actions/get-autocomplete-uk-address-by-sid/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "maf": "uk-rm-paf-mr",
    "addressSid": "00000000000$@sid^THR697289"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hopewiser/actions/get-autocomplete-uk-address-by-sid/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "maf": "uk-rm-paf-mr",
      "addressSid": "00000000000$@sid^THR697289"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `maf` | string | yes | Hopewiser MAF identity. This tenant is provisioned for uk-rm-paf-mr. Default: `uk-rm-paf-mr`. |
| `addressSid` | string | yes | The literal decoded Hopewiser autocomplete SID to expand. MindCloud URL-encodes query arguments when sending the request. Example: `00000000000$@sid^THR697289`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "isComplete": true,
      "isExpandable": true,
      "itemText": "string",
      "label1": "string",
      "label2": "string",
      "label3": "string",
      "label4": "string",
      "selected": true,
      "sid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `isComplete` | boolean | Whether this item contains a complete address. |
| `isExpandable` | boolean | Whether this item can be expanded. |
| `itemText` | string | Display text for the returned autocomplete item. |
| `label1` | string | First formatted address label line. |
| `label2` | string | Second formatted address label line. |
| `label3` | string | Third formatted address label line. |
| `label4` | string | Fourth formatted address label line. |
| `selected` | boolean | Whether this item has been selected and output fields are present. |
| `sid` | string | Hopewiser autocomplete search identity for this result. |

## Native endpoint

Through the native Hopewiser API, this operation is `GET /autoc/json/:maf` (base URL `https://cloud.hopewiser.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-autocomplete-uk-address-by-sid.md) for the provider-specific parameters and requirements.

