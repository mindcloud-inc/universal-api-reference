# <img src="https://images.mindcloud.co/apps/icons/anchor_1774294980147.png" alt="Anchor logo" width="28" height="28"> Anchor: Universal API

Automate browsers, run web tasks, and manage sessions

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/anchor/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://anchorbrowser.io
- **Vendor API docs:** https://docs.anchorbrowser.io

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Profiles](actions/list-profiles.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/anchor/actions/list-profiles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Browser Session

| Action | Operation | Description |
| --- | --- | --- |
| [End Browser Session](actions/end-browser-session.md) | delete | Deletes a browser session from Anchor. |
| [Get Browser Session](actions/get-browser-session.md) | read | Retrieves a browser session from Anchor. |
| [Keyboard Shortcut](actions/keyboard-shortcut.md) | update | Sends a keyboard shortcut in an Anchor session. |
| [List Browser Sessions](actions/list-browser-sessions.md) | read | Retrieves browser sessions from Anchor. |
| [Mouse Click](actions/mouse-click.md) | update | Clicks the mouse in an Anchor session. |
| [Navigate to URL](actions/navigate-to-url.md) | update | Navigates an Anchor session to a URL. |
| [Start Browser Session](actions/start-browser-session.md) | create | Creates a browser session in Anchor. |
| [Type Text](actions/type-text.md) | update | Types text in an Anchor session. |
| [Upload Files](actions/upload-files.md) | update | Uploads files to a browser session in Anchor. |

### Browser Session Page

| Action | Operation | Description |
| --- | --- | --- |
| [Get Browser Session Pages](actions/get-browser-session-pages.md) | read | Retrieves browser session pages from Anchor. |

### Pdf

| Action | Operation | Description |
| --- | --- | --- |
| [Get Page PDF](actions/get-page-pdf.md) | read | Retrieves a webpage PDF from Anchor. |

### Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Create Profile](actions/create-profile.md) | create | Creates a profile in Anchor. |
| [Delete Profile](actions/delete-profile.md) | delete | Deletes a profile from Anchor. |
| [Get Profile](actions/get-profile.md) | read | Retrieves a profile from Anchor. |
| [List Profiles](actions/list-profiles.md) | read | Retrieves profiles from Anchor. |

### Screenshot

| Action | Operation | Description |
| --- | --- | --- |
| [Screenshot Webpage](actions/screenshot-webpage.md) | read | Retrieves a webpage screenshot from Anchor. |
| [Take Session Screenshot](actions/take-session-screenshot.md) | read | Retrieves a browser session screenshot from Anchor. |

### Session Download

| Action | Operation | Description |
| --- | --- | --- |
| [List Session Downloads](actions/list-session-downloads.md) | read | Retrieves session downloads from Anchor. |

### Task Run

| Action | Operation | Description |
| --- | --- | --- |
| [Get Task Run Status](actions/get-task-run-status.md) | read | Retrieves task run status from Anchor. |
| [Run Task](actions/run-task.md) | create | Creates a task run in Anchor. |

### Web Task

| Action | Operation | Description |
| --- | --- | --- |
| [Get Web Task Status](actions/get-web-task-status.md) | read | Retrieves web task status from Anchor. |
| [Perform Web Task](actions/perform-web-task.md) | create | Performs a web task in Anchor. |

### Webpage

| Action | Operation | Description |
| --- | --- | --- |
| [Get Webpage Content](actions/get-webpage-content.md) | read | Retrieves rendered webpage or PDF content from Anchor. |
| [Web Unlocker](actions/web-unlocker.md) | read | Retrieves webpage content from bot-protected sites with Anchor Web Unlocker. |

