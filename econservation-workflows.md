## Workflows

**Conservation Unit**
- Starts recording at the point that a request has been approved

**Exhibitions**
- Would start at the proposal point

Make sure that the overlap is consistent.
- Capture Examination, Condition, and Treatment Reports for Anthropology objects.
- Record taking
- Management of requests

Most stuff is:
- Examination and Analysis 
- Treatment
- Condition Reports, either of FM objects on tour or display, or of objects loaned to FM for tour or display.

**[Condition Reports:github #689](https://github.com/fieldmuseum/EMu-Documentation/discussions/689)**
There is a baseline condition report. This is usually, but not always, the first condition report for a particular object in a particular project (loan, tour, or whatever). This is the condition report against which subsequent condition reports will be written. Typically, there is a condition report for each end of any transit.

1. For an FM object on tour, the sequence will likely be
* Outgoing condition report from FMNH 
* Incoming at first venue is the condition on arrival at the first venue
* Outgoing from first venue is the condition when leaving the first venue
* Incoming to second venue is the condition on arrival at the second venue
* Outgoing from second venue when leaving the first venue
…
Returning condition is the final condition report after all venues, before object is reintegrated into collections.

2. For a non-FM object going on a tour
* Incoming condition report on receipt of object from lender
* Outgoing condition report when leaving FMNH 
* Incoming at first venue is the condition on arrival at the first venue
* Outgoing from first venue is the condition when leaving the first venue
* Incoming to second venue is the condition on arrival at the second venue
* Outgoing from second venue when leaving the first venue
…
Returning condition is the final condition report after all venues, before object is returned to lender.

3. For an FM object going on display in FM, not traveling
* Outgoing condition report when leaving collections for exhibit.
* During condition report documents condition at some later date.
* During condition report documents condition at some further date.
…
Returning condition is the final condition report when display is over, before object is reintegrated into collections. 

4. For a non-FM object going on display in FM, not traveling (e.g., long-term loan object)
* Incoming condition report on receipt of object from lender.
* Outgoing condition report when placed on exhibit.
* During condition report documents condition at some later date.
* During condition report documents condition at some further date.
…
Returning condition is the final condition report when display is over, before object is reintegrated into collections. 

For Anthropology records, Conservation unit attaches to a parent Catalogue record if there is one even if items have been subbed out.



### Document workflow for Field Museum objects in EMu for Condition reports. 
* One-off conservation records for specimens not on exhibition & in need of conservation?
* How/Do Conservation records need to be associated?
* If a typo is made, who needs access to what?
* The Conservation records for “Condition Checks” would be visible from the Catalogue on the AllCon1Tab
* From the Catalogue, a user would only ever create a parent-Conservation record for a stand-alone condition check.  
* For specimens/objects on exhibition, child-Conservation records can be made from the Conservation module, for before/during/after treatment & checks.
* Hazard - how does “Hazard” data feed back to Catalogue?


### Document workflow for cataloging non-field museum objects in EMu for Condition reports. 
**Fossil Prep Lab workflow**
[Detailed workflow doc](https://docs.google.com/document/d/1riqtbsFDHML5_LmuSUKQEjny3ON7qMbX1hDkEEeBkKI)
- [github #690](https://github.com/fieldmuseum/EMu-Documentation/discussions/690)

[Reference docs](https://drive.google.com/drive/u/0/folders/11jWyP1I8MISVEg6bgzLhi4kmJGyMSwuf?ogsrc=32) Geology Directory:
- Re-mapping between Fossil Prep Record worksheet & EMu Conservation fields:
- - [Orig Fossil Prep wksht mapping](https://docs.google.com/presentation/d/1pFp7g0GmTqrYHLhp4TCJuncr1Q2s90GVRaB2tpxQvk0/edit#slide=id.p4)
- - [UT log Spreadsheet + EMu mapping](https://docs.google.com/spreadsheets/d/1xCl6LJZ3P_yvwN-YGLz8yEaP4kSQSqVwwqYtT0QN8ZE/edit#gid=336673993)

**Notes:**
overlap between specimen preparation workflow & conservation workflow
* There are legitimately different terms/record types around Conservation workflows for
- Exhibits -- "Condition Check"
- Conservation - "Analysis" & "Treatment"
- Geology - "Preparation"

--> new Conservation record type for Exhibits of "Condition Check", for checking 1 or more object/s (e.g., 57 turtles+ jar + lid? + alcohol?) in the scope of 1(?) econservation record
--> from here, Exhibits would request that Conservation does work based on condition check.
--> Conservation Dept creates conservation record/s of type "Analysis" &/or "Treatment" (1 Conservation record per object record)

--> Exhibitions needs to see Analysis/Treatment data [in ExObjs] for poison tests/hazards.

--> Geology / Preparation (Akiko) creates a econservation record of type "Preparation"
1st: Field number = Site number + consecutive number (e.g., “UT dd-mm-yyyy - site#”)
Might include multiple specimens, which will get “unc #” from bill
Document workflow for in-house versus external specimens

### Conservation Unit workflow:
Initial Report from EMu
Use this and the photos 
* Status report 
* Photo sheet for annotation
- - Colour space AdobeRGB for pdf engine on iPads doesn’t render as expect
* Sign-off sheet (based on the transaction attachment)
- - Form with info about incoming/outgoing condition
### Exhibits / Conservation iPad report workflow:
* Reports are hand written first and so to get them into EMu involves transcription, newer ones are pdf. Exhibitions conservation reports are pdfs. pdf expert on ipads***
* How to handle pdfs some are native electronic legacy ones are pdfs of paper? 

QUESTION: Can we see examples of the reports coming out of exhibitions and conservation?

### Reviewing History of Conservation [for a given object...] [21-Jun-2018]
Chris’s mockups are here:
- https://drive.google.com/drive/folders/17bOTrvFfSKvBVz-Gxy4j5KkaTFmDE6Mw 

Two Use Cases [at least]:
1. Exhibits needs to see history of conservation on a given object (from ecatalogue)
2. Conservation Dept needs to see history of conservation on a given object within a given project (from econservation)

Need to show the history of conservation records as shown in [Chris’s mockup](https://drive.google.com/file/d/1L00gBXiotKCO0KdagJR6m5micNkHvKCj/view?usp=sharing)?
- Request that eparties attachment field only displays eparties.NamBrief?

Or need to include a hierarchical view of some kind? (e.g., if incoming/outgoing treatments & or condition checks have a parent-child record? Or can be grouped by Venue or Location?)

Addition notes on the Condition Tab mock-up:
* Add a checkbox for No apparent change
- - If it is checked, no text can be entered in Condition Details; if not checked, text can be entered.
* Condition Status (LUT) 
- - Existing values need cleaning, but should map to a controlled vocab for each department.


### Analyses in Catalog and Conservation:
If AnaHazardous_tab = yes then the PriHazardousIndicator field is checked on the attached ecatalogue record.

Original screen design (AllSumTab) - https://drive.google.com/drive/u/0/folders/1fZrkPgvSctny09v2_D6qb0ZY6oaBMIxJ


### Recommend (econservation) vs Display (ecatalog):

### How does multi-venue reporting work?
Annotated set of media per venue?

Need attachment in Conservation to Condition Check module?
* “Running record of what happens to object during display within a given exhibition”
- - one condition check per treatment
* Where set of Multimedia for a given venue could then be attached)
* Condition report record types of “incoming”, “outgoing”, “returning”, “on-site/during”
* Add fields for:
- - Two Parties attachment fields
- - sign-off from FMNH
- - sign off from external venue/institution
- - Date
- - Read-through of Transaction record’s 

Winterthur has a tab in Catalog to show reverse attached Conservation record history
In Conservation module, would it help to add a tab to show list of associated Condition Checks (for the associated Object+Transaction)

How to write up reports/condition checks/conservation data off-line?
* Need remote access to EMu…
* In absence of that, set up a data-entry template that maps 1:1 to EMu Condition Checks &/or Conservation fields


## Existing
List (with links to) any workflow/procedure documents that is CURRENTLY active and in use where this is the primary module.

### [Conservation data entry existing standards.](http://intranet.fieldmuseum.org/emu/node/6292)

## Topic 10: Workflows Post development. 
DISCUSSION POINTS: (see discussions in Workflows segment)
DECISION(S): Condition Checks, Parent/Child, record sharing and Preparations need to be created/finalized after development

This topic was not transferred to github as a separate issue. The information here is now on the workflows wiki page here: 
DATA CHANGES:
[Data Changes Doc](https://docs.google.com/spreadsheets/d/1lnQg-MNZy2iVQ0OV1GtWUGrShPeAYzHP6GK7cz53zfI/edit#gid=0)
Pre new development
Post development
