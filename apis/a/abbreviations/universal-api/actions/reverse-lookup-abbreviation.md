# Abbreviations: Reverse Lookup Abbreviation



```
POST https://connect.mindcloud.co/v2/universal/apps/abbreviations/actions/reverse-lookup-abbreviation/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Abbreviations `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/abbreviations/actions/reverse-lookup-abbreviation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "term": "As Soon As Possible"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/abbreviations/actions/reverse-lookup-abbreviation/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "term": "As Soon As Possible"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `term` | string | yes | The full term or phrase to reverse-search for abbreviation matches, such as `As Soon As Possible`. Example: `As Soon As Possible`. |
| `sortby` | list | no | Sort order: popularity, alphabetical, or category. One of: `a`, `c`, `p`. Default: `p`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `categoryid` | string | no | Optional STANDS4 category id to search within, such as `MEDICAL`. Example: `MEDICAL`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "category": "string",
      "categoryname": "Ava Chen",
      "definition": "string",
      "id": "string",
      "score": "string",
      "term": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `category` | string | STANDS4 category code for this result. |
| `categoryname` | string | Display name for the result category. |
| `definition` | string | The definition found for the term. |
| `id` | string | STANDS4 result identifier. |
| `score` | string | STANDS4 relevance or rating score returned as a string. |
| `term` | string | The abbreviation or term for this result. |

## Native endpoint

Through the native Abbreviations API, this operation is `GET /abbr.php` (base URL `https://www.stands4.com/services/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/reverse-lookup-abbreviation.md) for the provider-specific parameters and requirements.

