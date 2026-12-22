# <img src="https://images.mindcloud.co/apps/icons/rat-genome-database_1776271318386.png" alt="Rat Genome Database logo" width="28" height="28"> Rat Genome Database: Universal API

Search genes, variants, QTLs, and strains

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/ratGenomeDatabase/latest
- **Category:** IT Operations / Database
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://rgd.mcw.edu
- **Vendor API docs:** https://rest.rgd.mcw.edu/rgdws/rgd-api-docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Species Types](actions/get-species-types.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ratGenomeDatabase/actions/get-species-types/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Annotation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Annotations By RGD ID](actions/get-annotations-by-rgd-id.md) | read |  |
| [Get Annotations For Term](actions/get-annotations-for-term.md) | read |  |

### Chromosome

| Action | Operation | Description |
| --- | --- | --- |
| [Get Chromosomes By Assembly](actions/get-chromosomes-by-assembly.md) | read |  |
| [Get Chromosomes By Primary Assembly](actions/get-chromosomes-by-primary-assembly.md) | read |  |

### Ensembl Gene Mapping

| Action | Operation | Description |
| --- | --- | --- |
| [Get Ensembl Gene Mapping](actions/get-ensembl-gene-mapping.md) | read |  |

### Gene

| Action | Operation | Description |
| --- | --- | --- |
| [Get Gene By RGD ID](actions/get-gene-by-rgd-id.md) | read |  |
| [Get Gene By Symbol](actions/get-gene-by-symbol.md) | read |  |
| [Get Gene Orthologs](actions/get-gene-orthologs.md) | read |  |
| [Get Genes Annotated](actions/get-genes-annotated.md) | read |  |
| [Get Genes By Keyword](actions/get-genes-by-keyword.md) | read |  |
| [Get Genes By Species](actions/get-genes-by-species.md) | read |  |
| [Get Genes In Region](actions/get-genes-in-region.md) | read |  |

### Gene Type

| Action | Operation | Description |
| --- | --- | --- |
| [Get Gene Types](actions/get-gene-types.md) | read |  |

### Map

| Action | Operation | Description |
| --- | --- | --- |
| [Get Map By Assembly](actions/get-map-by-assembly.md) | read |  |
| [Get Maps By Species](actions/get-maps-by-species.md) | read |  |
| [Get Species Maps Lookup](actions/get-species-maps-lookup.md) | read |  |

### Ncbi Gene Mapping

| Action | Operation | Description |
| --- | --- | --- |
| [Get NCBI Gene Mapping](actions/get-ncbi-gene-mapping.md) | read |  |

### News Item

| Action | Operation | Description |
| --- | --- | --- |
| [Get Last News](actions/get-last-news.md) | read |  |

### News Video

| Action | Operation | Description |
| --- | --- | --- |
| [Get Videos](actions/get-videos.md) | read |  |

### Pathway

| Action | Operation | Description |
| --- | --- | --- |
| [Search Pathways](actions/search-pathways.md) | read |  |

### Qtl

| Action | Operation | Description |
| --- | --- | --- |
| [Get QTL By RGD ID](actions/get-qtl-by-rgd-id.md) | read |  |
| [Get QTLs By Position](actions/get-qtl-list-by-position.md) | read |  |

### Quantitative Phenotype

| Action | Operation | Description |
| --- | --- | --- |
| [Get Phenotype Chart Info](actions/get-phenotype-chart-info.md) | read |  |

### Rat Strain

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Strains](actions/get-all-strains.md) | read |  |
| [Get Strain By RGD ID](actions/get-strain-by-rgd-id.md) | read |  |
| [Get Strains By Search Term](actions/get-strains-by-search-term.md) | read |  |

### Species Type Keys

| Action | Operation | Description |
| --- | --- | --- |
| [Get Species Types](actions/get-species-types.md) | read |  |

### Uniprot Mapping

| Action | Operation | Description |
| --- | --- | --- |
| [Get UniProt Mapping](actions/get-uni-prot-mapping.md) | read |  |

### Variant

| Action | Operation | Description |
| --- | --- | --- |
| [Get Variant By RS ID](actions/get-variant-by-rs-id.md) | read |  |
| [Get Variants By Position](actions/get-variants-by-position.md) | read |  |

