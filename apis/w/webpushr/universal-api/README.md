# <img src="https://images.mindcloud.co/apps/icons/webpushr_1774640993041.png" alt="Webpushr logo" width="28" height="28"> Webpushr: Universal API

Send, segment, and track website push notifications

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/webpushr/latest
- **Category:** Marketing
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.webpushr.com
- **Vendor API docs:** https://www.webpushr.com/docs/introduction-to-rest-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Subscriber Count](actions/get-subscriber-count.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webpushr/actions/get-subscriber-count/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (6)

### Push Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Send Push to All Subscribers](actions/send-push-to-all-subscribers.md) | create |  |
| [Send Push to Custom Attributes](actions/send-push-to-custom-attributes.md) | create |  |
| [Send Push to Segments](actions/send-push-to-segments.md) | create |  |
| [Send Push to Subscriber ID](actions/send-push-to-subscriber-id.md) | create |  |

### Push Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Push Status](actions/get-push-status.md) | read |  |

### Subscriber Count

| Action | Operation | Description |
| --- | --- | --- |
| [Get Subscriber Count](actions/get-subscriber-count.md) | read |  |

