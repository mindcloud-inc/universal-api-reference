# <img src="https://images.mindcloud.co/apps/icons/favicon-www-hopewiser-com-48x48_1777039118789.png" alt="Hopewiser logo" width="28" height="28"> Hopewiser: Universal API

Hopewiser provides cloud address lookup and validation APIs for UK and international address data.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/hopewiser/latest
- **Actions:** 12
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.hopewiser.com
- **Vendor API docs:** https://www.hopewiser.com/developer-document/developer-documentation/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Master Address Files](actions/list-master-address-files.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hopewiser/actions/list-master-address-files/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (12)

### Address Output Field

| Action | Operation | Description |
| --- | --- | --- |
| [List UK Address Output Fields](actions/list-uk-address-output-fields.md) | read |  |

### Address Search Index

| Action | Operation | Description |
| --- | --- | --- |
| [List UK Address Search Indexes](actions/list-uk-address-search-indexes.md) | read |  |

### Address Service Version

| Action | Operation | Description |
| --- | --- | --- |
| [Get UK Address Service Versions](actions/get-uk-address-service-versions.md) | read |  |

### Autocomplete Address

| Action | Operation | Description |
| --- | --- | --- |
| [Get Autocomplete UK Address By SID](actions/get-autocomplete-uk-address-by-sid.md) | read |  |

### Autocomplete Address Result

| Action | Operation | Description |
| --- | --- | --- |
| [Autocomplete UK Address](actions/autocomplete-uk-address.md) | read |  |

### Autocomplete Master Address File

| Action | Operation | Description |
| --- | --- | --- |
| [List Autocomplete Master Address Files](actions/list-autocomplete-master-address-files.md) | read |  |

### Autocomplete Output Field

| Action | Operation | Description |
| --- | --- | --- |
| [List Autocomplete Output Fields](actions/list-autocomplete-output-fields.md) | read |  |

### Autocomplete Service Version

| Action | Operation | Description |
| --- | --- | --- |
| [Get Autocomplete Service Versions](actions/get-autocomplete-service-versions.md) | read |  |

### International Country

| Action | Operation | Description |
| --- | --- | --- |
| [List International Countries](actions/list-international-countries.md) | read |  |

### Master Address File

| Action | Operation | Description |
| --- | --- | --- |
| [List Master Address Files](actions/list-master-address-files.md) | read |  |

### Uk Address

| Action | Operation | Description |
| --- | --- | --- |
| [Get UK Address By SID](actions/get-uk-address-by-sid.md) | read |  |

### Uk Address Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search UK Address](actions/search-uk-address.md) | read |  |

