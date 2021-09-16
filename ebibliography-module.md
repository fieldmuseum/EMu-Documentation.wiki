# What does an ebibliography record represent? 
A record in the Bibliography module represents a single published (or publishable) resource. If it is not directly attached to any other module it should be related in some way to our collections via a project.

## Tab Switching:
* Column Name: BibRecordType
* Lookup List: Publication Type
* Tab switching: Yes

## Record Types: 
* **Article** - usually has Journal as a Parent record.
* **Book** - a single self contained publication
* **Chapter** - use for Chapters that are a separate, independent article with different authors from the rest of the Book
* **Citation** - usually the lowest level in the hierarchy of the records. Indicates the page(s) being referenced
* **Journal** - a recurring publication containing one or more articles
* **Manuscript** - unpublished written work
* **Other** - any publication not covered in the other types (e.g. supplemental works, etc.)
* **Website** - Page or pages published on the internet (see Library of Congress style guide.)

## Record Structure: 
* **Parent/Child -> Hierarchical**: Bibliography records below the Book, Journal level should always have a “Published In” “Parent” attachment, this will them auto-generate data in the following fields: Summary string (all parent record information, Including Book (BooTitle), Journal (JouAbreviatedTitle), Dates (ArtPublicationDates, ChaPublicationDates) Volumes, Issues and Editions). In Citation type records: Authors ( CitAuthors_tab, CitRole_tab) and the complete summary string.  In the Taxonomy record when a bibliography record is chosen as the Primary Citation and the field AutAuthorsSame = Yes, the CitAuthors_tab, CitRole_tab values autofill the appropriate Authors fields and roles on the Authors tab (AllAutTab).

# STRUCTURAL CHANGES - Rationale [version 1](https://docs.google.com/document/d/1X53UXN715t0r-hSYboqNeQnPfwDNO2eFdrYRTs9wNR4)
## Reason(s) for Change Request 
Essentially, we want Bibliography to be easier to use, so that users will be more willing and able to enter bibliographic data into EMu.

## Details
Both NMNH and FMNH have designed proposals to make the Bibliography module in EMu easier to use for both intake of data and export of data.  This is a combination of both proposals that we think combine the best of both designs.  The background on each proposal can be found here.

Based on user feedback and conversations with librarian colleagues, we are proposing a new structure for the Bibliography module, along with a way to transition to the new structure. The focus is on transforming the bibliography module into one that handles references in two ways:

1. As pointers to existing external publications
> And be able to handle works that are not yet published online but will be (i.e., a placeholder for publications in development.)

**EMu is NOT the authority record of these works, but should be able to hold just enough data to allow users to find and attach to them in EMu, and then if necessary go to the full data elsewhere (not in EMu).**

2. Hold bibliographic references and citation data for unpublished works.

**In these cases the institutional instance of EMu IS the authority record for the work, and needs to hold enough information to accurately describe it.**

### Status
* Version tbd
* Funded : Pending Axiell Review
* Joint FMNH NMNH customisation


***

# Lookup Lists
## Publication Type
* **Column Names Affected**: 
* **Lookup Level**: 1
* **Security**:  “Locked + Admin” 
* **Usage**: 
* **Values**: 

> _Level 1_: `Article` `Book` `Chapter` `Citation` `Journal` `Manuscript` `Map` `Web Page`


