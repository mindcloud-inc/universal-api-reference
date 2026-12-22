# <img src="https://images.mindcloud.co/apps/icons/iubenda_1773867295268.png" alt="iubenda logo" width="28" height="28"> iubenda: Universal API

Connect to the iubenda Consent Database HTTP API to manage consents, subjects, legal notices, and consent proof documents.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/iubenda/latest
- **Category:** Productivity / Legal & Contracts
- **Actions:** 15
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.iubenda.com/
- **Vendor API docs:** https://www.iubenda.com/en/help/6484-consent-solution-http-api-documentation/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Subjects](actions/list-subjects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iubenda/actions/list-subjects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (15)

### Consent

| Action | Operation | Description |
| --- | --- | --- |
| [Create Consent](actions/create-consent.md) | create | Creates a consent in iubenda. |
| [Get Consent](actions/get-consent.md) | read | Retrieves a consent from iubenda. |
| [Get Latest Consent for Subject](actions/get-latest-consent-for-subject.md) | read | Retrieves the latest consent for a subject from iubenda. |
| [List Consents](actions/list-consents.md) | read | Retrieves consents from iubenda. |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Create Document](actions/create-document.md) | create | Creates a document in iubenda. |
| [Get Document](actions/get-document.md) | read | Retrieves a document from iubenda. |
| [List Documents](actions/list-documents.md) | read | Retrieves documents from iubenda. |

### Legal Notice

| Action | Operation | Description |
| --- | --- | --- |
| [Create Legal Notice](actions/create-legal-notice.md) | create | Creates a legal notice in iubenda. |
| [Get Legal Notice Version](actions/get-legal-notice-version.md) | read | Retrieves a legal notice version from iubenda. |
| [List Legal Notice Versions](actions/list-legal-notice-versions.md) | read | Retrieves legal notice versions from iubenda. |
| [List Legal Notices](actions/list-legal-notices.md) | read | Retrieves legal notices from iubenda. |

### Subject

| Action | Operation | Description |
| --- | --- | --- |
| [Create Subject](actions/create-subject.md) | create | Creates a subject in iubenda. |
| [Get Subject](actions/get-subject.md) | read | Retrieves a subject from iubenda. |
| [List Subjects](actions/list-subjects.md) | read | Retrieves subjects from iubenda. |
| [Update Subject](actions/update-subject.md) | update | Updates a subject in iubenda. |

