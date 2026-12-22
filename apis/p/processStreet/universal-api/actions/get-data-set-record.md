# Process Street: Get Data Set Record



```
POST https://connect.mindcloud.co/v2/universal/apps/processStreet/actions/get-data-set-record/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Process Street `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/processStreet/actions/get-data-set-record/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "dataSetId": "string",
    "dataSetRecordId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/processStreet/actions/get-data-set-record/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "dataSetId": "string",
      "dataSetRecordId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dataSetId` | string | yes | The ID of the data set. |
| `dataSetRecordId` | string | yes | The ID of the data set record. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "audit": {},
      "cells": [
        {}
      ],
      "dataSetId": "string",
      "id": "string",
      "organizationId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `audit` | object |  |
| `cells` | array<object> |  |
| `dataSetId` | string |  |
| `id` | string |  |
| `organizationId` | string |  |

## Native endpoint

Through the native Process Street API, this operation is `GET /data-sets/:dataSetId/records/:dataSetRecordId` (base URL `https://public-api.process.st/api/v1.1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-data-set-record.md) for the provider-specific parameters and requirements.

