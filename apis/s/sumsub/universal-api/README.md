# <img src="https://images.mindcloud.co/apps/icons/id-mo-s8fl7k-logos_1776968481631.jpeg" alt="Sumsub logo" width="28" height="28"> Sumsub: Universal API

Digital identity verification and compliance platform for KYC, AML screening, fraud prevention, transaction monitoring, and business verification.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sumsub/latest
- **Category:** IT Operations / Security & Compliance
- **Actions:** 17
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://sumsub.com
- **Vendor API docs:** https://docs.sumsub.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Verification Levels](actions/list-verification-levels.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sumsub/actions/list-verification-levels/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (17)

### Applicant

| Action | Operation | Description |
| --- | --- | --- |
| [Get Applicant-Facing Consents](actions/get-applicant-facing-consents.md) | read |  |
| [Get Applicant Review History](actions/get-applicant-review-history.md) | read |  |
| [List Applicant Actions](actions/list-applicant-actions.md) | read |  |
| [List Applicant Notes](actions/list-applicant-notes.md) | read |  |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Get Document Image Metadata](actions/get-document-image-metadata.md) | read |  |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Add Applicant Note](actions/add-applicant-note.md) | create |  |
| [Add Applicant Tags](actions/add-applicant-tags.md) | create |  |
| [Approve Applicant](actions/approve-applicant.md) | update |  |
| [Blocklist Applicant](actions/blocklist-applicant.md) | update |  |
| [Create Applicant](actions/create-applicant.md) | create |  |
| [Edit Applicant Note](actions/edit-applicant-note.md) | update |  |
| [Generate Access Token](actions/generate-access-token.md) | create |  |
| [Get Applicant Data](actions/get-applicant-data.md) | read |  |
| [Get Applicant Data By External User ID](actions/get-applicant-data-by-external-user-id.md) | read |  |
| [Get Applicant Review Status](actions/get-applicant-review-status.md) | read |  |
| [Import Applicant From Archive](actions/import-applicant-from-archive.md) | create |  |
| [List Verification Levels](actions/list-verification-levels.md) | read |  |

