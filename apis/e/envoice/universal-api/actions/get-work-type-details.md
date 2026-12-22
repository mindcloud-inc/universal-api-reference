# Envoice: Get Work Type Details

Retrieves work type details from Envoice.

```
POST https://connect.mindcloud.co/v2/universal/apps/envoice/actions/get-work-type-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Envoice `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/envoice/actions/get-work-type-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workTypeId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/envoice/actions/get-work-type-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workTypeId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `workTypeId` | number | yes | Work type identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "CreatedOn": "2026-05-07T12:00:00.000Z",
      "ErrorMessages": [
        "string"
      ],
      "Id": 1,
      "IsFaulted": true,
      "Title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `CreatedOn` | date | Work type creation timestamp. |
| `ErrorMessages` | array<string> | Error messages returned by Envoice. |
| `Id` | number | Work type identifier. |
| `IsFaulted` | boolean | Whether the request failed. |
| `Title` | string | Work type title. |

## Native endpoint

Through the native Envoice API, this operation is `GET worktype/details` (base URL `https://www.envoice.in/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-work-type-details.md) for the provider-specific parameters and requirements.

