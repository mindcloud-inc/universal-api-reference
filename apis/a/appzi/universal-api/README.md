# <img src="https://images.mindcloud.co/apps/icons/appzi_1774549365290.png" alt="Appzi logo" width="28" height="28"> Appzi: Universal API

Collect website feedback and user surveys with Appzi portal-based widgets, targeting, and triggers.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/appzi/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 39
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.appzi.com
- **Vendor API docs:** https://docs.appzi.io/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Portal Survey Configurations](actions/list-portal-survey-configurations.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/appzi/actions/list-portal-survey-configurations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "portalToken": "fYbQ6"
  }
}'
```

## Actions (39)

### Debug Data

| Action | Operation | Description |
| --- | --- | --- |
| [Add Debug Metadata](actions/add-debug-metadata.md) | update | Generates Appzi debug metadata settings. |

### Feedback Data

| Action | Operation | Description |
| --- | --- | --- |
| [Add Custom Feedback Data](actions/add-custom-feedback-data.md) | update | Generates Appzi custom feedback data settings. |
| [Add Feedback Metadata](actions/add-feedback-metadata.md) | update | Generates Appzi feedback metadata settings. |
| [Generate Dynamic Feedback Data](actions/generate-dynamic-feedback-data.md) | create | Generates Appzi dynamic feedback data settings. |

### Installation

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Client Bundle Install Instructions](actions/generate-client-bundle-install-instructions.md) | create | Generates Appzi client bundle installation instructions. |
| [Generate Client Framework Install Instructions](actions/generate-client-framework-install-instructions.md) | create | Generates client framework install snippets for Appzi. |
| [Generate JavaScript Loader](actions/generate-java-script-loader.md) | create | Generates an Appzi JavaScript loader snippet. |
| [Generate One-Line Install Script](actions/generate-one-line-install-script.md) | create | Generates a one-line Appzi install script. |
| [Generate Settings Object](actions/generate-settings-object.md) | create | Generates an Appzi settings object snippet. |
| [Generate SSR Install Instructions](actions/generate-ssr-install-instructions.md) | create | Generates SSR install snippets for Appzi. |

### Installation Verification

| Action | Operation | Description |
| --- | --- | --- |
| [Verify Installation](actions/verify-installation.md) | read | Retrieves an installation verification checklist from Appzi. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Capture Canvas WebGL Content](actions/capture-canvas-web-gl-content.md) | read | Retrieves a canvas and WebGL capture snippet from Appzi. |
| [Configure Appzi CSP Headers](actions/configure-appzi-csp-headers.md) | read | Retrieves CSP header directives from Appzi. |
| [Enable WCAG Mode](actions/enable-wcag-mode.md) | read | Retrieves Appzi WCAG mode guidance. |
| [Exclude Elements From Screenshots](actions/exclude-elements-from-screenshots.md) | read | Retrieves a screenshot exclusion snippet from Appzi. |
| [Include Appzi Script Under CSP](actions/include-appzi-script-under-csp.md) | read | Retrieves Appzi CSP script inclusion guidance. |
| [Prepare CSP-Compatible Appzi Install](actions/prepare-csp-compatible-appzi-install.md) | read | Retrieves a CSP-safe installation plan from Appzi. |
| [Use Standard Accessibility Mode](actions/use-standard-accessibility-mode.md) | read | Retrieves Appzi standard accessibility mode guidance. |

### Portal Survey Configuration

| Action | Operation | Description |
| --- | --- | --- |
| [List Portal Survey Configurations](actions/list-portal-survey-configurations.md) | read | Retrieves portal survey configurations from Appzi. |

### Screenshot Configuration

| Action | Operation | Description |
| --- | --- | --- |
| [Capture Specific Elements In Screenshots](actions/capture-specific-elements-in-screenshots.md) | read | Retrieves a screenshot element-capture snippet from Appzi. |
| [Enable Client-Side Screenshot Renderer](actions/enable-client-side-screenshot-renderer.md) | read | Retrieves a client-side screenshot renderer snippet from Appzi. |
| [Enable Screenshot Debug Mode](actions/enable-screenshot-debug-mode.md) | read | Retrieves a screenshot debug mode snippet from Appzi. |
| [Use Client-Side Screenshot Renderer](actions/use-client-side-screenshot-renderer.md) | read | Retrieves Appzi client-side screenshot renderer guidance. |
| [Use Default Screenshot Renderer](actions/use-default-screenshot-renderer.md) | read | Retrieves Appzi default screenshot renderer guidance. |

### Survey Event

| Action | Operation | Description |
| --- | --- | --- |
| [Filter Events By Survey ID](actions/filter-events-by-survey-id.md) | read | Retrieves a survey event filter snippet from Appzi. |
| [Get Event Object Structure](actions/get-event-object-structure.md) | read | Retrieves the Appzi survey event object structure. |
| [Listen For Survey Events](actions/listen-for-survey-events.md) | read | Retrieves a survey event listener snippet from Appzi. |
| [Trigger Function On Survey Open](actions/trigger-function-on-survey-open.md) | create | Generates an Appzi survey-open handler snippet. |

### Survey Trigger

| Action | Operation | Description |
| --- | --- | --- |
| [Open Survey From Ready Callback](actions/open-survey-from-ready-callback.md) | create | Generates an Appzi ready-callback survey trigger snippet. |
| [Open Survey Inline](actions/open-survey-inline.md) | create | Generates an inline Appzi survey trigger snippet. |
| [Open Survey On Page Load](actions/open-survey-on-page-load.md) | create | Generates an Appzi page-load survey trigger snippet. |
| [Open Survey Via HTML Attribute](actions/open-survey-via-html-attribute.md) | create | Generates an Appzi HTML-attribute survey trigger snippet. |

### Targeting Configuration

| Action | Operation | Description |
| --- | --- | --- |
| [Configure Auto-Triggers](actions/configure-auto-triggers.md) | read | Retrieves Appzi auto-trigger configuration guidance. |
| [Enable Server-Side Trigger Tracking](actions/enable-server-side-trigger-tracking.md) | read | Retrieves a server-side trigger tracking snippet from Appzi. |
| [Use Custom JavaScript Targeting](actions/use-custom-java-script-targeting.md) | read | Retrieves a custom JavaScript targeting snippet from Appzi. |
| [Use Default Targeting Rules](actions/use-default-targeting-rules.md) | read | Retrieves default targeting rules and a snippet from Appzi. |

### User Data

| Action | Operation | Description |
| --- | --- | --- |
| [Set Lifecycle Targeting Metadata](actions/set-lifecycle-targeting-metadata.md) | update | Generates Appzi lifecycle targeting metadata settings. |
| [Set User Identification](actions/set-user-identification.md) | update | Generates an Appzi user identification settings snippet. |
| [Track User Context Data](actions/track-user-context-data.md) | update | Generates Appzi user context tracking settings. |

