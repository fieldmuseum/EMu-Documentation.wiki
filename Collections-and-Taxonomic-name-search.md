# Collections search filters: front-end labels and EMu fields

These are the fields behind the filters on www.fieldmuseum.org, as of the 2026-11-16 release.

Both searches query **Elasticsearch**, which holds an export of EMu, not EMu itself. A filter
therefore sees a field as it was at the last export.

**Match** says how a filter compares what is typed with the field. Neither kind is fuzzy.

- **Exact value**: the whole field must equal what was typed, ignoring case. `Felidae` finds
  `Felidae` but not `Felidae sp.`
- **Phrase**: the words typed must appear in that order somewhere in the field.
  `Quercus alba` finds `Quercus alba L.`, and `Reich` finds `R. J. Reich`.

## Collections Search (`/collections-search`)

Each result is one **ecatalogue** record. The esites fields come from the record's attached
site, and the record matches if any of its sites matches.

### Checkboxes

| Filter label     | EMu module | EMu field                    | Checked means  |
| ---------------- | ---------- | ---------------------------- | -------------- |
| Has Media        | ecatalogue | `MulHasMultiMedia`           | value is `Y`   |
| Tissue Available | ecatalogue | `PriMammalsIndicatorTissue`  | value is `Yes` |

### Text filters (in panel order)

| Filter label                   | EMu module | EMu field                | Match       |
| ------------------------------ | ---------- | ------------------------ | ----------- |
| Catalog                        | ecatalogue | `CatCatalog`             | Exact value |
| Catalog Subset                 | ecatalogue | `CatCatalogSubset`       | Exact value |
| Catalog Number                 | ecatalogue | `DarCatalogNumber`       | Exact value |
| Scientific Name / Subject Code | ecatalogue | `DarScientificName`      | Phrase      |
| Barcode                        | ecatalogue | `ObjEcode`               | Exact value |
| Description                    | ecatalogue | `DesObjectName`          | Phrase      |
| Materials                      | ecatalogue | `DesMaterials`           | Phrase      |
| Cultural Affiliation           | ecatalogue | `DesEthnicGroupSubgroup` | Phrase      |
| Cultural Period                | ecatalogue | `AttPeriod`              | Exact value |
| Higher Geography               | ecatalogue | `DarHigherGeography`     | Phrase      |
| Country                        | esites     | `PolPD1`                 | Exact value |
| State/Province                 | esites     | `PolPD2`                 | Exact value |
| County                         | esites     | `PolPD3`                 | Exact value |
| Precise Locality               | esites     | `PolLocality`            | Phrase      |
| Coordinates Available          | ecatalogue | `PriCoordinateIndicator` | Exact value |
| Higher Classification          | ecatalogue | `DarHigherTaxon`         | Phrase      |
| Phylum                         | ecatalogue | `DarPhylum`              | Exact value |
| Class                          | ecatalogue | `DarClass`               | Exact value |
| Order                          | ecatalogue | `DarOrder`               | Exact value |
| Family                         | ecatalogue | `DarFamily`              | Exact value |
| Genus                          | ecatalogue | `DarGenus`               | Exact value |
| Species                        | ecatalogue | `DarSpecies`             | Exact value |
| Subspecies                     | ecatalogue | `DarSubspecies`          | Exact value |
| Earliest Period                | ecatalogue | `DarEarliestPeriod`      | Exact value |
| Formation                      | ecatalogue | `DarFormation`           | Phrase      |
| Collector                      | ecatalogue | `DarCollector`           | Phrase      |
| Date Collected                 | ecatalogue | `ColDateCollected`       | Phrase      |
| Project                        | ecatalogue | `CatProject`             | Phrase      |
| IRN                            | ecatalogue | `irn`                    | Exact value |
| GUID                           | ecatalogue | `AdmGUIDPreferredValue`  | Exact value |

### Other criteria on the same page

| Front end                                   | EMu module | EMu field       | Notes                                                                                                                                                         |
| ------------------------------------------- | ---------- | --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Department tabs (Anthropology, Botany, Geology, Zoology) | ecatalogue | `CatDepartment` | Exact value.                                                                                                                                                  |
| Taxonomy IRN (not in the panel)             | etaxonomy  | `irn`           | Set by the "View our holdings" link on the taxonomic name search. Matches the IRN of any identification on the record, past or current, so it also finds specimens that were once identified as that name. |
| Search bar                                  | all        | every field     | Every field in the record.                                                                                                                                    |

## Taxonomic Name Search (`/collections-search/taxonomy`)

Each result is one **etaxonomy** record, a name rather than a specimen.

### Checkbox

| Filter label       | EMu module | EMu field              | Checked means  |
| ------------------ | ---------- | ---------------------- | -------------- |
| Currently Accepted | etaxonomy  | `ClaCurrentlyAccepted` | value is `Yes` |

### Text filters (in panel order)

| Filter label    | EMu module | EMu field           | Match       |
| --------------- | ---------- | ------------------- | ----------- |
| Scientific Name | etaxonomy  | `ClaScientificName` | Phrase      |
| Common Name     | etaxonomy  | `ComName`           | Phrase      |
| Author          | etaxonomy  | `AutAuthorString`   | Phrase      |
| Rank            | etaxonomy  | `ClaRank`           | Exact value |
| Kingdom         | etaxonomy  | `ClaKingdom`        | Exact value |
| Phylum          | etaxonomy  | `ClaPhylum`         | Exact value |
| Class           | etaxonomy  | `ClaClass`          | Exact value |
| Order           | etaxonomy  | `ClaOrder`          | Exact value |
| Family          | etaxonomy  | `ClaFamily`         | Exact value |
| Genus           | etaxonomy  | `ClaGenus`          | Exact value |
| Species         | etaxonomy  | `ClaSpecies`        | Exact value |
| Subspecies      | etaxonomy  | `ClaSubspecies`     | Exact value |
| IRN             | etaxonomy  | `irn`               | Exact value |

### Department tabs

These do not use a department field the way the Collections Search tabs do.

| Tab     | EMu field(s)                         | Rule                                                                                                                                  |
| ------- | ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------- |
| Botany  | `ClaApplicableCode`                  | `ICBN` or `ICBN-P`                                                                                                                    |
| Zoology | `ClaApplicableCode`                  | `ICZN` or `ICZN-P`                                                                                                                    |
| Geology | `SecDepartment`, `ClaApplicableCode` | `SecDepartment` is any of Geology, Physical Geology, Fossil Invertebrates, Fossil Vertebrates, Paleobotany or Palaeobotany, **and** `ClaApplicableCode` is not `Minerals` |

### Search bar

The search bar does not search every field. It searches these etaxonomy fields:
`ClaScientificName` (weighted highest), `ComName` (weighted next), `AutAuthorString`,
`ClaKingdom`, `ClaPhylum`, `ClaSubphylum`, `ClaSuperclass`, `ClaClass`, `ClaSubclass`,
`ClaInfraclass`, `ClaSuperorder`, `ClaOrder`, `ClaSuborder`, `ClaInfraorder`, `ClaSuperfamily`,
`ClaFamily`, `ClaSubfamily`, `ClaTribe`, `ClaSubtribe`, `ClaGenus`, `ClaSubgenus`, `ClaSpecies`,
`ClaSubspecies` and `irn`.

## Two things to check

- **Collections Search's "Order" through "Subspecies"** come from the catalogue record's Darwin
  Core fields (`DarOrder`, `DarFamily` and so on). They do not come from the attached etaxonomy
  record. The Taxonomic Name Search filters with the same labels use the etaxonomy `Cla*` fields.
  So if those two sources disagree for a specimen, the two pages will give different answers.
- **"Scientific Name / Subject Code"** queries only `DarScientificName`. It finds subject codes
  only if they are stored in that field.
