# <img src="https://images.mindcloud.co/apps/icons/pypi-icon_1776874815848.png" alt="PyPI logo" width="28" height="28"> PyPI: Universal API

Public read-only integration for the Python Package Index (PyPI), including project metadata, release metadata, file listings, provenance, and registry statistics.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pyPI/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 5
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://pypi.org/
- **Vendor API docs:** https://docs.pypi.org/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get File Provenance](actions/get-file-provenance.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pyPI/actions/get-file-provenance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "project": "sampleproject",
    "version": "4.0.0",
    "filename": "sampleproject-4.0.0.tar.gz"
  }
}'
```

## Actions (5)

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Get File Provenance](actions/get-file-provenance.md) | read | Retrieves provenance for a PyPI distribution file. |
| [Get Project Files Index](actions/get-project-files-index.md) | read | Retrieves distribution download URLs for a PyPI project. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Metadata](actions/get-project-metadata.md) | read | Retrieves project metadata and release history from PyPI. |

### Releases

| Action | Operation | Description |
| --- | --- | --- |
| [Get Release Metadata](actions/get-release-metadata.md) | read | Retrieves release metadata, ownership, and vulnerabilities from PyPI. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get PyPI Stats](actions/get-py-pi-stats.md) | read | Retrieves package size statistics from PyPI. |

