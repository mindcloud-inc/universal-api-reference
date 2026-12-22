# HubSpot: List Pipelines

Retrieves pipelines from HubSpot.

```
POST https://connect.mindcloud.co/v2/universal/apps/hubspotApp/actions/list-pipelines/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HubSpot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hubspotApp/actions/list-pipelines/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "objectType": "tickets"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hubspotApp/actions/list-pipelines/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "objectType": "tickets"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `objectType` | string | yes | The object type whose pipelines to retrieve, such as deals or tickets. Example: `tickets`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "archived": true,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "displayOrder": 1,
      "id": "string",
      "label": "string",
      "stages": [
        {}
      ],
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archived` | boolean | Whether the pipeline is archived. |
| `createdAt` | date | When the pipeline was created. |
| `displayOrder` | number | The pipeline display order. |
| `id` | string | The pipeline ID. |
| `label` | string | The pipeline display label. |
| `stages` | array<object> | The stages belonging to the pipeline. |
| `updatedAt` | date | When the pipeline was last updated. |

## Native endpoint

Through the native HubSpot API, this operation is `GET crm/v3/pipelines/:objectType` (base URL `https://api.hubapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-pipelines.md) for the provider-specific parameters and requirements.

