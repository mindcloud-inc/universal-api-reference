# <img src="https://images.mindcloud.co/apps/icons/unnamed-11_1774874065695.png" alt="Uwear.ai logo" width="28" height="28"> Uwear.ai: Universal API

Generate fashion images, videos, clothing items, and avatars

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/uwearai/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 19
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://uwear.ai
- **Vendor API docs:** https://docs.dev.uwear.ai/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get All Clothing Items](actions/get-all-clothing-items.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uwearai/actions/get-all-clothing-items/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (19)

### Avatar

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Avatar](actions/delete-avatar.md) | delete | Deletes an existing avatar from Uwear.ai. |
| [Get All Avatars](actions/get-all-avatars.md) | read | Retrieves avatars from Uwear.ai. |
| [Get Avatar Details](actions/get-avatar-details.md) | read | Retrieves avatar details from Uwear.ai. |
| [Save Avatar](actions/save-avatar.md) | create | Creates an avatar from a generation result in Uwear.ai. |
| [Update Avatar](actions/update-avatar.md) | update | Updates an existing avatar in Uwear.ai. |

### Avatar Generation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Avatar](actions/create-avatar.md) | create | Creates an avatar generation in Uwear.ai. |

### Clothing Item

| Action | Operation | Description |
| --- | --- | --- |
| [Create New Clothing Item](actions/create-new-clothing-item.md) | create | Creates a new clothing item in Uwear.ai. |
| [Delete Clothing Item](actions/delete-clothing-item.md) | delete | Deletes an existing clothing item from Uwear.ai. |
| [Get All Clothing Items](actions/get-all-clothing-items.md) | read | Retrieves clothing items from Uwear.ai. |
| [Get Clothing Item Details](actions/get-clothing-item-details.md) | read | Retrieves clothing item details from Uwear.ai. |
| [Update Clothing Item](actions/update-clothing-item.md) | update | Updates an existing clothing item in Uwear.ai. |

### Edited Generation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Edit](actions/create-edit.md) | create | Creates an edited generation in Uwear.ai. |

### Generated Video

| Action | Operation | Description |
| --- | --- | --- |
| [Create Video](actions/create-video.md) | create | Creates a video generation in Uwear.ai. |

### Generation Request

| Action | Operation | Description |
| --- | --- | --- |
| [Create Generation](actions/create-generation.md) | create | Creates a generation in Uwear.ai. |
| [Get All Generations](actions/get-all-generations.md) | read | Retrieves generations from Uwear.ai. |
| [Get Generation Details](actions/get-generation-details.md) | read | Retrieves generation details from Uwear.ai. |

### Generation Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Generation Results](actions/get-all-generation-results.md) | read | Retrieves generation results from Uwear.ai. |
| [Get Generation Result Details](actions/get-generation-result-details.md) | read | Retrieves generation result details from Uwear.ai. |

### Upscaled Media

| Action | Operation | Description |
| --- | --- | --- |
| [Create Upscale](actions/create-upscale.md) | create | Creates an upscale generation in Uwear.ai. |

