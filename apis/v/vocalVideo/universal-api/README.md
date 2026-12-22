# <img src="https://images.mindcloud.co/apps/icons/vocal-video_1773935161110.png" alt="Vocal Video logo" width="28" height="28"> Vocal Video: Universal API

Monitor Vocal Video responses and published videos via webhooks

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/vocalVideo/latest
- **Category:** Marketing
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://vocalvideo.com
- **Vendor API docs:** https://help.vocalvideo.com/article/23-using-the-subscription-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account](actions/get-account.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vocalVideo/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (7)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read | Retrieves account details from Vocal Video. |

### Reply

| Action | Operation | Description |
| --- | --- | --- |
| [List Replies](actions/list-replies.md) | read | Retrieves reply samples from Vocal Video. |

### Reply Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Subscribe to Replies](actions/subscribe-to-replies.md) | create | Creates a reply webhook subscription in Vocal Video. |
| [Unsubscribe from Replies](actions/unsubscribe-from-replies.md) | delete | Deletes a reply webhook subscription from Vocal Video. |

### Storyboard

| Action | Operation | Description |
| --- | --- | --- |
| [List Storyboards](actions/list-storyboards.md) | read | Retrieves storyboard samples from Vocal Video. |

### Storyboard Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Subscribe to Storyboards](actions/subscribe-to-storyboards.md) | create | Creates a storyboard webhook subscription in Vocal Video. |
| [Unsubscribe from Storyboards](actions/unsubscribe-from-storyboards.md) | delete | Deletes a storyboard webhook subscription from Vocal Video. |

