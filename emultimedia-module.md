# What does an emultimedia record represent? 
A multimedia record is the place to link external files to EMu and add data about the files that make them searchable. These files can include things like images, videos, word docs, pdfs, etc. They do not include URLs or documents that are published and available through the bibliography module.

A Multimedia record is the combination of one asset (one master file, URL [for anything other than published documents, which belong in a Bibliography record], or file reference) and the metadata about that asset.  Metadata describes the asset itself -- e.g., technical details about an image file and how it was created, not details about the subject depicted in the image.  Information about a Multimedia record’s subject/s and context is reflected through its attachment to other modules (e.g., Catalogue, Taxonomy, Events, etc).

If a Multimedia record represents a digitized version of physical multimedia (e.g., photographic film, analog recordings), the Multimedia record should only describe the digital file.  Details about the physical media belong in the Catalogue record for the physical object. [See Library/Photo Archives Catalogue standards](https://docs.google.com/document/d/1YU1XbHQmAM8sx1B2ah1XO4hcS5oQmF-0f2SbArjfqDg/edit#heading=h.cq6n201ystyu)

What is the DAMS
* Archive for digitized Museum media
* Web-serving 

Born Digital Museum Collections and the Multimedia Module
Emultimedia is the home HUB module for collections which are born digital.  Examples include the Photo Archives Department Collection. For these units of the museum ecatalogue has a secondary role and is where documentation of physical objects (film, specimen, artefact etc.) related to the media asset is done. Connection to the physical object is made on the multimedia tab of the catalogue record.

## Tab Switching:
* Column Name: MulDocumentType [hidden field]
* Lookup List: _(Is there a lookup list tied to the MulDocumentType field?)_
* Tab switching: Yes/No

## Record Types: 
> File 
* A record for a file that occupies storage space (e.g., an image or audio file)
> URL
* A record for a URL (e.g., http://www.youtube.com/watch?v=7CEvRNWk0WA)
> Reference 
* A record for a directory (e.g., a filepath on networked storage)


## Record Structure: 
_**Flat, Network, or Hierarchical;**_ Most Multimedia records have a flat structure -- e.g., a stand-alone image asset with no derivatives. Multimedia can have a network structure to associate assets and URL or storage-references -- e.g., a URL record for the published location of a multimedia asset can be associated with that asset’s Multimedia record.
Multimedia records can have hierarchical (parent/child) structure for derivatives (e.g., A record for a full-resolution CT dataset is the parent of a derivative lower-resolution dataset.)


## Mandatory Fields
* MulTitle [Title]
* MulDescription [Description]
* DetMediaRightsRef [Rights]
* Multimedia [Multimedia or Supplementary_tab]: At least one must not be null by 1 week from insert date (See decision under topic 6.)

***

# STRUCTURAL CHANGES: Rationale
## Reason(s) for Change Request [[version 3](https://drive.google.com/file/d/1zndaWjzhFgrSbmGVeJChjxqO-zo-bo8r/view?usp=sharing)]
### Status
* Version 5.1
* Funded - In Live
* FMNH Specific customisation
## Details
* Consolidate feature set, functionality and links for all departments. Expand for use by Non-Exhibitions departments.
* Make it easier to duplicate a new event from an existing one. New "Clone Events" tool includes copy over of exhobjects data.
* Include more refined image associations with notes (New Media Tab)


