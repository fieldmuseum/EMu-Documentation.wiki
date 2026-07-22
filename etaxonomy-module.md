# [FAQ](https://github.com/fieldmuseum/EMu-Documentation/discussions/categories/faqs?discussions_q=category%3AFAQs+label%3Aetaxonomy) | [Q&A](https://github.com/fieldmuseum/EMu-Documentation/discussions?discussions_q=label%3Aetaxonomy++) | [ISSUES](https://github.com/fieldmuseum/EMu-Documentation/issues?q=is%3Aissue+is%3Aopen+label%3Aetaxonomy)/[_closed_](https://github.com/fieldmuseum/EMu-Documentation/issues?q=is%3Aissue+label%3Aetaxonomy+is%3Aclosed) | [LUTS](https://github.com/fieldmuseum/EMu-Documentation/tree/master/lookuplists/etaxonomy) | [data cleanup](https://github.com/fieldmuseum/EMu-Documentation/issues?q=is%3Aissue+is%3Aopen+label%3A%22data+cleanup%22+label%3Aetaxonomy) | [Workflows](https://github.com/fieldmuseum/EMu-Documentation/wiki/etaxonomy-workflows)


# Pending Structural Changes : Yes

# What does an etaxonomy record represent? 
A Taxonomy record represents the legal or ethical documentation related to a given set of museum work or collections.  It can represent one of the following:

For Biological collections, the Taxonomy module represents a repository of all Linnaean taxonomy and their associated data.  Each record represents one taxon and its citations, descriptions/traits, protections, histories, and ranges/distributions.  Relationships between records can be hierarchical, synonymous, or both.

For Physical Geology collections, a Taxonomy record represents levels in mineral and meteorite taxonomies.

Taxonomy records are used as a specimen “description” in the Catalogue, and as a taxonomic ordering system for collections and repository of ongoing taxonomic research.

## Current Sub class Status
Subclassed?: **Yes**

***

## Tab Switching:
* Column Name: ClaApplicableCode
* Lookup List: Taxonomic Code
* Tab switching: Yes

***

## Record Types: 
* ICZN | ICZN-P
* ICN | ICBN-P | ICBN
* Minerals
* Meteorites

***

## Record Structure: 
**Flat.** (There are no attachments to records of the same module.)

**Hierarchical.**  A parent/child relationship inherent to the nature of a Taxonomy record and its data.The record itself inherits data from its parent and/or there may be logic that changes data, based on the presence of a parent/child attachment.
**Network.** Synonymies involve attachments to records of the same type 
**Sequential.**  There are attachments to records of the same type, and a defined sequence-order between attached records.



***
## Fields
### Mandatory
* ClaApplicableCode
* ClaKingdom

### Unique
* 
### Ditto Skip
*
### Insert Defaults
*
### Query Defaults

***

## Attachment Field Display Values
* AutBasionymAuthorsRef_tab.NamTaxonomicName
* AutCombAuthorsRef_tab.NamTaxonomicName

***

## Software Dependencies
*

***

## Resources -> Tools
* [Search EOL](https://github.com/fieldmuseum/EMu-Documentation/blob/master/registry/etaxonomy/eregistry_Search_EOL.csv)
* [Search IPNI FamilyNo](https://github.com/fieldmuseum/EMu-Documentation/blob/master/registry/etaxonomy/eregistry_Search_IPNI_familyNo.csv)
* [Search IUCN RedList](https://github.com/fieldmuseum/EMu-Documentation/blob/master/registry/etaxonomy/eregistry_Search_IUCN_RedList.csv)
* [Search Sealifebase](https://github.com/fieldmuseum/EMu-Documentation/blob/master/registry/etaxonomy/eregistry_Search_Sealifebase.csv)
* [Search TROPICOS](https://github.com/fieldmuseum/EMu-Documentation/blob/master/registry/etaxonomy/eregistry_Search_TROPICOS_plantname.csv)
* [Search WORMS](https://github.com/fieldmuseum/EMu-Documentation/blob/master/registry/etaxonomy/eregistry_Search_WORMs.csv)

***

## Page Views
* SynonymView: nuthatch (shared with multiple collections/manager/intern groups)
* SynView2: jjones (shared with Admin)
* SynView3: kwebbink (shared with Admin)

***

## Summary String(s)
### Default
irn 

 	e.g. (irn xxx):

### Applicable Code (ClaApplicableCode) 
#### = ICZN, ICZN-P, ICN, ICBN, ICBN-P

ClaScientificName

 	e.g. (325063):  Graphium xenocles (Doubleday, 1842)

#### = Minerals

“[“ +  ClaMinDanaClass + “.” + ClaMinDanaType + “.” + ClaMinDanaGroup + “] - “ + ClaMinChemistry

 	e.g. (irn 570236):  [ 52.2.2.9 ] - CCa10(Mg,Fe)2Al4Si9O34(OH)4

#### = Meteorites

“[Meteorite] - “ + ClaScientificName

 	e.g. (irn 681839):  [Meteorite] - L7

***
# STRUCTURAL CHANGES: Rationale
## Reason(s) for Change Request [version 5.1](https://drive.google.com/file/d/1CCuD_98O_iYDaYhjRfo3RhNskG5rV4Vc/view?usp=drive_link)]
### Status
* Version 5 - 2014: 
* Funded - Yes 
* FMNH Specific customisation

## Details
- DAMS fields
- Mineralogy etaxonomy updates


***
# STRUCTURAL CHANGES: Rationale
## Reason(s) for Change Request [[version 6.3]](https://drive.google.com/file/d/13BJ1rH1UyH1xHPkG9ued1xVCIL2hUxr1/view?usp=sharing)]
### Status
* Version 9 - 4 August 2023: In test. [[Testing Notes](https://docs.google.com/document/d/1lisMMb1KOKN1Y1M2c3c8Oa43lLD-a3WBRyzZry4jgCA)]
* Funded - Yes [IT (IMLS Empowered)]
* FMNH Specific customisation

## Details
* Updates for identification keys
* Rare and Endangered, CITES tracking for loans across departments
* DwC traits
* Updates for Physical Geology (Minerals, Meteorites, Rocks etc.)

