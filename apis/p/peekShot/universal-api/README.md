# <img src="https://images.mindcloud.co/apps/icons/peekshot-icon_1776976781927.png" alt="PeekShot logo" width="28" height="28"> PeekShot: Universal API

Capture webpage and HTML screenshots, then retrieve screenshot jobs, lists, and projects from PeekShot.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/peekShot/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 5
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://peekshot.com
- **Vendor API docs:** https://docs.peekshot.com/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Projects](actions/list-projects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/peekShot/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (5)

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from PeekShot with optional filtering. |

### Screenshot

| Action | Operation | Description |
| --- | --- | --- |
| [Create Screenshot from HTML](actions/create-screenshot-from-html.md) | create | Creates a screenshot from HTML in PeekShot. |
| [Create Screenshot from URL](actions/create-screenshot-from-url.md) | create | Creates a screenshot from a URL in PeekShot. |
| [Get Screenshot](actions/get-screenshot.md) | read | Retrieves a screenshot by request ID from PeekShot. |
| [List Screenshots](actions/list-screenshots.md) | read | Retrieves screenshots from PeekShot with optional filtering. |

