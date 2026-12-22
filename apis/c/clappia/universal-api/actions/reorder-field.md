# Clappia: Reorder Field

Updates app field order in Clappia.

```
POST https://connect.mindcloud.co/v2/universal/apps/clappia/actions/reorder-field/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Clappia `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clappia/actions/reorder-field/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "appId": "string",
    "sourcePageIndex": 1,
    "targetPageIndex": 1,
    "sourceSectionIndex": 1,
    "targetSectionIndex": 1,
    "indexInTargetSection": 1,
    "fieldName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clappia/actions/reorder-field/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "appId": "string",
      "sourcePageIndex": 1,
      "targetPageIndex": 1,
      "sourceSectionIndex": 1,
      "targetSectionIndex": 1,
      "indexInTargetSection": 1,
      "fieldName": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `appId` | string | yes | Clappia app ID. |
| `sourcePageIndex` | number | yes | Zero-based page index containing the field to move. |
| `targetPageIndex` | number | yes | Zero-based page index where the field should be moved. |
| `sourceSectionIndex` | number | yes | Zero-based section index containing the field to move. |
| `targetSectionIndex` | number | yes | Zero-based section index where the field should be moved. |
| `indexInTargetSection` | number | yes | Zero-based insertion index inside the target section. |
| `fieldName` | string | yes | Variable name of the field to move. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Clappia API returns.

## Native endpoint

Through the native Clappia API, this operation is `POST /appdefinitionv2/reorderField` (base URL `https://api-public-v4.clappia.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/reorder-field.md) for the provider-specific parameters and requirements.

