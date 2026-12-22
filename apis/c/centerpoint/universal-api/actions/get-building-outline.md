# Centerpoint: Get Building Outline



```
POST https://connect.mindcloud.co/v2/universal/apps/centerpoint/actions/get-building-outline/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Centerpoint `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/centerpoint/actions/get-building-outline/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "BUILDING_OUTLINES_ID": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/centerpoint/actions/get-building-outline/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "BUILDING_OUTLINES_ID": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `BUILDING_OUTLINES_ID` | number | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attributes": {
        "aerialUrl": "https://example.com",
        "buildingDivisionId": 1,
        "createdAt": "string",
        "customOutline": {
          "center": [
            1
          ],
          "label": [
            {}
          ],
          "paths": [
            {}
          ],
          "zoom": 1
        },
        "deletedAt": {},
        "label": "string",
        "outline": {
          "center": [
            1
          ],
          "label": [
            {}
          ],
          "paths": [
            {}
          ],
          "zoom": 1
        },
        "updatedAt": "string"
      },
      "id": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attributes.aerialUrl` | string |  |
| `attributes.buildingDivisionId` | number |  |
| `attributes.createdAt` | string |  |
| `attributes.customOutline.center` | array<number> |  |
| `attributes.customOutline.label` | array<object> |  |
| `attributes.customOutline.paths` | array<object> |  |
| `attributes.customOutline.zoom` | number |  |
| `attributes.deletedAt` | object |  |
| `attributes.label` | string |  |
| `attributes.outline.center` | array<number> |  |
| `attributes.outline.label` | array<object> |  |
| `attributes.outline.paths` | array<object> |  |
| `attributes.outline.zoom` | number |  |
| `attributes.updatedAt` | string |  |
| `id` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Centerpoint API, this operation is `GET building_outlines/:BUILDING_OUTLINES_ID` (base URL `https://api.centerpointconnect.io/centerpoint/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-building-outline.md) for the provider-specific parameters and requirements.

