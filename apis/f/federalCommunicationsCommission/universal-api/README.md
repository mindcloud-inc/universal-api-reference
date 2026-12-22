# <img src="https://images.mindcloud.co/apps/icons/federal-communications-commission_1776877927141.png" alt="Federal Communications Commission logo" width="28" height="28"> Federal Communications Commission: Universal API

Access FCC Public Inspection Files APIs for broadcast and cable facility data, contours, public file folders, files, search, history, and supported entity-management operations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/federalCommunicationsCommission/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://publicfiles.fcc.gov/
- **Vendor API docs:** https://publicfiles.fcc.gov/developer

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Search Facilities](actions/search-facilities.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/federalCommunicationsCommission/actions/search-facilities/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Applications

| Action | Operation | Description |
| --- | --- | --- |
| [List Facility Applications](actions/list-facility-applications.md) | read | Retrieves FCC facility applications by entity ID. |

### Cable

| Action | Operation | Description |
| --- | --- | --- |
| [Get Cable Details by PSID](actions/get-cable-details-by-psid.md) | read | Retrieves FCC cable details by PSID. |
| [Get Cable Relationship by COALS ID](actions/get-cable-relationship-by-coals-id.md) | read | Retrieves FCC cable relationships by COALS ID. |
| [List Cable Communities by PSID](actions/list-cable-communities-by-psid.md) | read | Retrieves FCC cable communities by PSID. |
| [List Cable EEO](actions/list-cable-eeo.md) | read | Retrieves FCC cable EEO records by grouping. |
| [Update Cable Operator Address](actions/update-cable-operator-address.md) | update | Updates an FCC cable operator address. |
| [Update Cable Principal Address](actions/update-cable-principal-address.md) | update | Updates an FCC cable principal address. |
| [Update Cable Service Employee Units](actions/update-cable-service-employee-units.md) | update | Updates FCC cable service employee units. |
| [Update Cable Service Zip Codes](actions/update-cable-service-zip-codes.md) | update | Updates FCC cable service ZIP codes. |

### Contours

| Action | Operation | Description |
| --- | --- | --- |
| [Get Broadcast Contour](actions/get-broadcast-contour.md) | read | Retrieves FCC broadcast contour data by service and identifier. |

### Dbs

| Action | Operation | Description |
| --- | --- | --- |
| [Get DBS EEO by Facility](actions/get-dbs-eeo-by-facility.md) | read | Retrieves FCC DBS EEO records by facility ID. |
| [Get DBS Entity by FRN](actions/get-dbs-entity-by-frn.md) | read | Retrieves FCC DBS entity details by FRN. |
| [Update DBS Licensee Address](actions/update-dbs-licensee-address.md) | update | Updates an FCC DBS licensee address. |

### Entity Access

| Action | Operation | Description |
| --- | --- | --- |
| [Get Entity Access Token](actions/get-entity-access-token.md) | read | Retrieves an FCC entity access token. |

### Facilities

| Action | Operation | Description |
| --- | --- | --- |
| [Get Facility by ID](actions/get-facility-by-id.md) | read | Retrieves an FCC facility by entity ID. |
| [List Facilities by Service Type](actions/list-facilities-by-service-type.md) | read | Retrieves FCC facilities by service type. |
| [List Facility EEO](actions/list-facility-eeo.md) | read | Retrieves FCC facility EEO records by entity ID. |
| [List Facility Ownership](actions/list-facility-ownership.md) | read | Retrieves FCC facility ownership records by entity ID. |
| [Search Facilities](actions/search-facilities.md) | read | Retrieves FCC facilities matching a keyword. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Get File Details](actions/get-file-details.md) | read | Retrieves FCC OPIF file details by file ID. |
| [List File History](actions/list-file-history.md) | read | Retrieves FCC OPIF file change history. |
| [Move File](actions/move-file.md) | update | Moves an FCC OPIF file to a new folder. |
| [Rename File](actions/rename-file.md) | update | Updates the name of an FCC OPIF file. |
| [Restore File](actions/restore-file.md) | update | Restores an FCC OPIF file. |
| [Upload File](actions/upload-file.md) | create | Uploads a file to FCC OPIF. |

### Folders

| Action | Operation | Description |
| --- | --- | --- |
| [Create Folder](actions/create-folder.md) | create | Creates a new FCC OPIF folder. |
| [Get Folder by ID](actions/get-folder-by-id.md) | read | Retrieves an FCC OPIF folder and its contents. |
| [Get Folder by Path](actions/get-folder-by-path.md) | read | Retrieves an FCC OPIF folder by path. |
| [List Folder History](actions/list-folder-history.md) | read | Retrieves FCC OPIF folder change history. |
| [List More Public Folders](actions/list-more-public-folders.md) | read | Retrieves FCC OPIF More Public Files folders. |
| [List Parent Folders](actions/list-parent-folders.md) | read | Retrieves FCC OPIF parent folders. |
| [Rename Folder](actions/rename-folder.md) | update | Updates the name of an FCC OPIF folder. |
| [Restore Folder](actions/restore-folder.md) | update | Restores an FCC OPIF folder. |

### Logos

| Action | Operation | Description |
| --- | --- | --- |
| [Upload Entity Logo](actions/upload-entity-logo.md) | create | Uploads an FCC entity logo file. |

### Relationships

| Action | Operation | Description |
| --- | --- | --- |
| [Get Relationship by FRN](actions/get-relationship-by-frn.md) | read | Retrieves FCC relationships by FRN. |
| [Get Service Relationship by FRN](actions/get-service-relationship-by-frn.md) | read | Retrieves FCC service relationships by FRN. |

### Sdars

| Action | Operation | Description |
| --- | --- | --- |
| [Get SDARS EEO by Facility](actions/get-sdars-eeo-by-facility.md) | read | Retrieves FCC SDARS EEO records by facility ID. |
| [Get SDARS Entity by FRN](actions/get-sdars-entity-by-frn.md) | read | Retrieves FCC SDARS entity details by FRN. |
| [Update SDARS Licensee Address](actions/update-sdars-licensee-address.md) | update | Updates an FCC SDARS licensee address. |

### Search

| Action | Operation | Description |
| --- | --- | --- |
| [Search Files and Folders](actions/search-files-and-folders.md) | read | Finds FCC OPIF files and folders by search key. |

