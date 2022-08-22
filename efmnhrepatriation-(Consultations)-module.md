# [FAQ]() | [Q&A](https://github.com/fieldmuseum/EMu-Documentation/discussions?discussions_q=label%3A%22efmnhrepatriation+%28Consultations%29%22) | [ISSUES](https://github.com/fieldmuseum/EMu-Documentation/issues?q=is%3Aissue+label%3A%22efmnhrepatriation+%28Consultations%29%22+)

# What does an efmnhrepatriation (Consultation) record represent? 
A Consultation module record documents an interaction between Field Museum Staff and/or external individuals. The main purpose of the interaction being requests for access to, or information about, specimens and artifacts. 

A Consultation may lead to the creation of an Event record to document the products (virtual or not) of an interaction.

## Record Types:
Column Name:  InfRecordType[1]; ResPurpose[2]
Lookup List:  Consultation Record Type [1-2]
[Tab switching](https://docs.google.com/document/d/1We4C_JDq_PuW2gPetRHCQ4WcT2ScPMdnS9_H4qMGoIQ/edit#heading=h.q5l4gv5uuyo3): Yes

### All Departments
1. **Info Request** - Requests for specimen lists, localities, georeferencing, document scanning requests, answering questions eg "Is something is in the collection?", requests for field notes, data collection (measurements, tooth counts, etc.) from specimen. May include photography as part of the request. 
    - Purpose (ResPurpose):
      - **Object Identification**
      - **Object Locate**
2. **Meeting** - for in-house meetings related to collections, for example: Anthro Acquisition Committee meetings. 
3. **Non-Research Visit** - for visits not involving the academic use of specimens/collections/library, e.g. - school groups, students, artists, tour groups, handling of teaching collections
4. **Photo Request** - where the primary purpose of the request is that a member of staff eg in-house photographer, collections staff or contractor photographs objects/specimens/collections.
    - Purpose (ResPurpose):
      - **Special Event** - for a photography request for an event. Used by special events staff mainly.
      - **Object Documentation** - for photography request of collections objects or specimens.
5. **Research Visit** - For visitors who come to [scientifically] work using specimens or other collections or library material. Handling of research collections.

### Repatriation Group
For the Repatriation Department, there are 3 different consultation module record types:
1. **Interaction** - Interactions between FMNH Repatriation staff and external individuals includes correspondence and communication.
2. **Repatriation Request** - Formal requests from tribes or organizations for the repatriation of collections.
3. **Visit** - Repatriation visits are named visit.

## Tab Switching

- Column Name:  IntInteractionType
- Lookup List:  Interaction Type
- Tab switching:  Yes (*)
- When InfRecordType = **Interaction**, the following Interaction Type (IntInteractionType) values also switch tabs:
  - **Inventory** - A collections inventory shared with a tribe or organization.
  - **Summary** - A collections summary report shared with a tribe or organization.
  - **Traditional Care** - Shared information from a tribe or organization about traditional care procedures for collections.
  - **Email / Fax / Inter-Office Memo / Letter / Phone Call** - Correspondence between FMNH Repatriation and external individuals.

## Record Structure: 
Flat; There are no attachments to records of the same module. See [How to document multi-email conversations](https://github.com/fieldmuseum/EMu-Documentation/discussions/530).

***

## Fields
### Mandatory
* 
### Unique
* 
### Ditto Skip
*
### Insert Deafults
*
### Query Defaults

***

## Software Dependencies
*

***

## Resources -> Tools
*

***

# STRUCTURAL CHANGES - Rationale
## Reason(s) for Change Request [version 3]
Standardise the use of the module to make it more efficient and reflect consolidation of internal processes and workflows. Prepare for newer versions of EMu by not transferring bad data structures and dirty data.

### Status
* Proposed

## Details
* Consolidate feature set, functionality and links for all departments. Expand for use by Exhibitions department
* Consolidate across workflows e.g., between catalogued & uncatalogued items
* Better integrate with existing modules. In particular erights, emovements. Attach records rather than enter free/detached text
* Automate read-through of data wherever possible e.g. object descriptions data from catalogue into objects table
* Reduce redundancy in data structure. Remove duplicated fields, reduce the number of tabs,  reduce and streamline look up tables.
* Make reporting more efficient and reliable. Sharing reports where possible. 
* Streamline connections to the catalogue for object counts
* Make Return Objects work properly/better. Use autofill or read-through of data wherever possible. Increase consistency of data through validation
* Improve notification functionality. For scheduled reminders. For warnings on data changes
* Fix existing issues. Additional rows added to object tables.

