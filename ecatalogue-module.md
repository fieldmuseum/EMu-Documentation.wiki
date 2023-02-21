# [FAQ](https://github.com/fieldmuseum/EMu-Documentation/discussions/categories/faqs?discussions_q=category%3AFAQs+label%3Aecatalogue) | [Q&A](https://github.com/fieldmuseum/EMu-Documentation/discussions?discussions_q=label%3Aecatalogue++) | [ISSUES](https://github.com/fieldmuseum/EMu-Documentation/issues?q=is%3Aissue+is%3Aopen+label%3Aecatalogue)

# What does a record in the Catalogue module represent?

A catalogue record represents one identification history -- "identification" in terms of taxonomy, object-kind, provenience, age, or otherwise. For Natural History collections this can include type status. A record cannot be both a record of a single individual AND a record of multiple individuals at the same time.

## Record Types: 

> **a single individual/item [ClassOfRecord = Single]**
* in 1 part (1 Catalogue record) 
* split up into many parts prepared in 1 or many ways.
* _Generally “Specimen” or “Object”_

> **or a group of many individuals [ClassOfRecord = Group]**
* prepared in 1 or many ways.
* _Generally a “Lot”_

> **Or an summary of formed collections [ClassOfRecord = Inventory]** 
* may or may not yet be data-entered as lots or individuals 
* Categorized level inventory of lots/Specimens (for example taxonomic or stratigraphic) existing in formed collections. This is separate from a “back-log” inventory of specimens/items that have been accessioned but not yet integrated into a formed collection. For example an Insect Collection Unit”
* _Generally a “Collection Unit”_


## Record Structure:

**Hierarchical Parent/Child Associations, and Network Relationships**

In this module, Parent/Child Associations can reflect a whole item and its related sub-parts. A child record can inherit data from its parent and/or there may be logic that changes data, based on the presence of a parent/child attachment.
Network Relationships can also reflect natural history relationships between separate items, to document [Darwin Core Resource Relationships](https://rs.gbif.org/extension/dwc/resource_relationship_2022-02-02.xml).


***
# STRUCTURAL CHANGES: Rationale
## Reason(s) for Change Request: [6c NEW TAB: Preps/Parts - Consolidated Backend Table. Unified Specimen/Parts Schema SOW v1.1](https://drive.google.com/file/d/1XvToqt1V0pO24Lvj_025uu5vbrvQ5yuO)- April 2021
* To show the consolidated backend table of all Preps/Parts/Counts fields. All fields here are read-through/display-only from their respective data entry tabs. Primarily for use by Admins.
### Status
* Version 5.1
* Funded - In Test
* FMNH Specific customisation


## Details: 
The consolidated table is an extension of the existing multivalued table on the AllPreMTab. New fields have been added to the table to replace the existing:
1. phenology MV table on the AllPheTab (Phenology
2. Lot History MV table on the AllLotTab (Lot History - DEPRECATED)
3. Lot Details MV Table on the AllLot2Tab (Lot Lots - DEPRECATED)

[FMNH Googledoc](https://docs.google.com/document/d/1vYe8zqbPDapWqTg5bps69amJxS9J7A8IIAlQOC4il5A)

***
# STRUCTURAL CHANGES: Rationale
## Reason(s) for Change Request: [6a EXISTING TAB: AllMea2Tab (Measurements)](https://drive.google.com/file/d/1O3VoGyPxZUXu4kF1mXaGnzW3qTQLcZGK/view?usp=share_link) - March 2021
* Development to consolidate multiple measurements tabs.

### Status
* Version 5.1
* Funded - In Live
* FMNH Specific customisation

## Details
The Measurements tab can be used to accommodate both quantitative and qualitative data. The data recorded here should be a measurable value, quantity or character. (Measurements of reproductive Organs are recorded here.) Use the Description tab for more verbose, formatted, descriptive information. (Observations of reproduction are recorded on the Description Tab.)

[FMNH pdf](https://drive.google.com/file/d/1GyGUQTkIxT3k1KNPGJNAd0WbfEsJo2U-/view?usp=share_link) 

***
# STRUCTURAL CHANGES: Rationale

## Reason(s) for Change Request [5 NEW TAB: AllRelNhTab Relationship dwc:Resource Relationship Extension SOW Version 1.4](https://docs.google.com/document/d/1I0f-nP-LWfEogEmOo0ird8LPBRzgRxf_gEq3wqGrM5Y)
* Development of a client-wide relationships tab to accommodate the related resources DwC extension.

### Status
* Version 5.1 / 6.2
* Funded - In Live
* FMNH Specific customisation

## Details
Provide a generic implementation of the Darwin Core Resource Relationship Extension along with specific changes required by FMNH, NMNH and MPM for the TPT TCN. 

All work will be carried out on the latest source code version of EMu. The current release is EMu 6.2. Hence FMNH, NMNH and MPM will be required to upgrade to EMu 6.2 to have the work incorporated. FMNH have indicated that due to current undertakings they are unable to upgrade to EMu 6.2. In order to implement the client changes for FMNH the Natural History Catalogue changes will have to be back ported to EMu 5.1.

* Add DwC tabs to base Natural History catalogue (Generic - FMNH, NMNH)
* Add DwC tabs and back-end fields to Darwin Core module
* Add Relationship tab to base Natural History catalogue
* Customise Relationship tab for Parent/Child link (Specific) (No longer required)
* Add client-side fields outside the DwC standard (Generic/Specific?)
* Add client-side logic for Relationships tab (Generic/Specific)
* Add new fields to each back-end catalogue (Specific)
* Add server-side logic to each back-end catalogue (Specific)

Axiell Ticket: [JIRA#361](https://jira.axiell.com/browse/FMNH-361)

Post Axiell SOW FMNH Specific Relationship Tab - [Original FMNH Proposal (Pre Combo with NMNH) pdf](https://drive.google.com/file/d/1O3VoGyPxZUXu4kF1mXaGnzW3qTQLcZGK/view?usp=share_link)

[TPT Project Report for Axiell Development](https://docs.google.com/document/d/13RvBdGJks6CW4obZbTE-ImFBbWSANBPGB-QnqMYsXn0)

[FMNH pdf](https://drive.google.com/file/d/1Vug6AUfCqx2Ff7SXfXYCuLYt1XCXyTp3/view?usp=share_link)

