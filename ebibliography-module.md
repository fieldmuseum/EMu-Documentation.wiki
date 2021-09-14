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

# STRUCTURAL CHANGES - Rationale
## Reason(s) for Change Request 

### Status
* Version 5.1
* Funded 
* FMNH specific customisation


## Details


# Lookup Lists
## Publication Type
* **Column Names Affected**: 
* **Lookup Level**: 1
* **Security**:  “Locked + Admin” 
* **Usage**: 
* **Values**: 

> _Level 1_: `Article` `Book` `Chapter` `Citation` `Journal` `Manuscript` `Map` `Web Page`


