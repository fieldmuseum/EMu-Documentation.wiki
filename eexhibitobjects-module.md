# [FAQ](https://github.com/fieldmuseum/EMu-Documentation/discussions/categories/faqs?discussions_q=category%3AFAQs+label%3Aeexhibitobjects) | [Q&A](https://github.com/fieldmuseum/EMu-Documentation/discussions?discussions_q=label%3Aeexhibitobjects++) | [ISSUES](https://github.com/fieldmuseum/EMu-Documentation/issues?q=is%3Aissue+is%3Aopen+label%3Aeexhibitobjects) | [PROJECT](https://github.com/fieldmuseum/EMu-Documentation/projects/1)

# What does an eexhibitobjects record represent? 
Exhibit objects are a wrapper around a catalogue record (either an artefact/specimen/component that belongs to the Field Museum or one on loan from another institution). Its purpose is to keep track all of the specifics about the use of that artefact/specimen/component relative to an event (e.g. An exhibition). 

The catalogue record is used to keep track of: 
- Long term maintenance, 
- Conservation,
- Location,
- Disposal

Note: A Component catalogue record represents things like mounts, panels, cases, crates 

Each record represents an instance of a particular object’s inclusion in an exhibition. They are created for exhibit components e.g. Mounts, panels, cases, crates and for catalogued  objects (see record types below). 

The fields in Exhibition Objects module serve as an extension or “wrapper” around a catalog record to provide the fields needed to document its use in an exhibition. New exhibition object records are automatically generated when a catalog record is attached to the Objects tab of an Exhibition Event record.

***

## Tab Switching:
* Column Name: N/A
* Lookup List: N/A
* Tab switching: No

***

## Record Types: 

eexhibitobject record types are derived from the associated catalogue record and its Departmental catalogue hierarchy.

- See each departments catalogue for more detail.

***

## Record Structure: 
Network; There are attachments to records of the same type but no hierarchy exists ie they are lateral attachments 
Sequential:  There are attachments to records of the same type, and a defined sequence-order between attached records. 

***
## Fields
### Mandatory
* NONE
### Unique
* 
### Ditto Skip
*
### Insert Defaults
*
### Query Defaults
* 
### Attachment Field Display Values
#### ecatalogue
* StaObject (Catalog Object)→SummaryData
* Case(Catalog)→GeoSpecimenNo (New)
* RegCrate(Catalog)→GeoSpecimenNo (New)
#### eevents
* OveEventNumberAndShortName (Event)→EveShortNameAndNumber (Current)
#### elocations
* StaCurrentLocation (Location)→Default (Current)
#### enarratives
* DevGraphic (Narratives)→enarratives:NarTitle (Updated to keep the same)
#### eparties
* MeaMeasuredBy_tab (Parties)→Default (Current)
* TraMountMaker (Parties)→Default (Current)
* EnvHumidityDeterminedBy (Parties)→Default (Current)
* EnvIlluminationDeterminedBy (Parties)→Default (Current)
* EnvTemperatureDeterminedBy (Parties)→Default (Current)
#### erights
* RigPermitDeclaration_tab (Rights)→Default (Current)
* NteAttributedTo_nesttab (Parties)→Default (Current)
#### ebibilography
* NteBibliography_nesttab (Bibliography)→Default (Current)
#### eexhibitobject
* RotRotationObject_tab→Default (Current)

***
## Software Dependencies
*

***

## Resources -> Tools
* NONE

***
## Summary String(s)
Requests and updates to the summary string should be submitted as issues and tagged `eexhibitobjects`. When approved they should be documented in structural changes.

### Default
"[" + StaEventCatalogueNumber + "]" + StaSectionTitle + ";" +  ecatalogue.SummaryData + StaStatus + 


***

# STRUCTURAL CHANGES: Rationale
## Reason(s) for Change Request [[version 2](https://drive.google.com/file/d/1maErNTZXzSOOG-GoT0Q73l-0DD0fNWHa/view?usp=sharing)]
### Status
* Version XX
* Funded - [In test]
* FMNH Specific customisation

## Details
