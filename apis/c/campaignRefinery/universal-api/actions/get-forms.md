# Campaign Refinery: Get Forms

Retrieves all forms from Campaign Refinery.

```
POST https://connect.mindcloud.co/v2/universal/apps/campaignRefinery/actions/get-forms/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Campaign Refinery `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/campaignRefinery/actions/get-forms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/campaignRefinery/actions/get-forms/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "campaign_id": 1,
      "form_created_dts": "2026-05-07T12:00:00.000Z",
      "form_id": 1,
      "form_name": "Ava Chen",
      "form_uuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `campaign_id` | number | Associated campaign ID when present. |
| `form_created_dts` | date | Form creation timestamp. |
| `form_id` | number | Campaign Refinery numeric form ID. |
| `form_name` | string | Form name. |
| `form_uuid` | string | Campaign Refinery form UUID. |

## Native endpoint

Through the native Campaign Refinery API, this operation is `GET /forms/get-forms` (base URL `https://app.campaignrefinery.com/rest`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-forms.md) for the provider-specific parameters and requirements.

