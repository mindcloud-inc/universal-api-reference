# Kontent.ai: Delete management taxonomy group

Deletes a taxonomy group from Kontent.ai.

```
POST https://connect.mindcloud.co/v2/universal/apps/kontentai/actions/delete-management-taxonomy-group/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kontent.ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kontentai/actions/delete-management-taxonomy-group/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "taxonomyGroupIdentifier": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kontentai/actions/delete-management-taxonomy-group/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "taxonomyGroupIdentifier": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `taxonomyGroupIdentifier` | string | yes | Kontent.ai taxonomy group identifier to delete. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `success` | boolean | Whether the delete request completed successfully. |

## Native endpoint

Through the native Kontent.ai API, this operation is `DELETE https://manage.kontent.ai/v2/projects/:environment_id/taxonomies/:taxonomy_group_identifier` (base URL `https://deliver.kontent.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-management-taxonomy-group.md) for the provider-specific parameters and requirements.

