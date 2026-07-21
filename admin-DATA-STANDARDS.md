# What is Darwin Core (dwc)?
[Darwin Core (DwC)](https://dwc.tdwg.org/) is a standard maintained by the Darwin Core maintenance group. It includes a glossary of terms (in other contexts these might be called properties, elements, fields, columns, attributes, or concepts) intended to facilitate the sharing of information about biological diversity by providing identifiers, labels, and definitions. Darwin Core is primarily based on taxa, their occurrence in nature as documented by observations, specimens, samples, and related information.

# What is Audiovisual Core (ac)?
The Audiovisual Core Multimedia Resources Metadata Schema [Audiovisual Core](https://tdwg.github.io/ac/guide/) is a data standard for exchanging data describing biodiversity multimedia resources and collections produced by the GBIF/TDWG joint Multimedia Resources Metadata Task Group. 

# What is the Humboldt Extension (eco)?
The [Humboldt Extension for Ecological Inventories](https://eco.tdwg.org/) is a data standard intended to facilitate the sharing of information about ecological inventories by providing identifiers, labels, definitions, usage comments and examples.

# What are Local Contexts and "TK Labels"?
[Local Contexts](https://localcontexts.org) is a global initiative that supports Indigenous communities with tools that can reassert cultural authority in heritage collections and data. They maintain [Traditional Knowledge (TK) Labels](https://localcontexts.org/labels/traditional-knowledge-labels/) and other resources to help Indigenous communities repatriate knowledge and gain control over how data is collected, managed, displayed, accessed, and used in the future.

# What is H2i?
HHI (pronouced H-2-i) was/is a very draft proposal for an anthropological extension to the Access to Biological Collection Data schema [ABCD](https://www.tdwg.org/standards/abcd/) that was proposed by [Charles Copp in a 2012 presentation.](https://www.slideserve.com/cooper/an-anthropology-extension-for-the-abcd-schema). We have used this as a jumping off point to create a standard json output from EMu xml for our cultural collections, documentation can be found in the our [EMu-xml-to-json github repo](https://github.com/fieldmuseum/EMu-xml-to-json)

# What is Latimer Core (ltc)?
The Latimer Core (lc) collection descriptions standard will be a successor to the unratified draft Natural Collections Description (ncd) data standard, whose development has been discontinued. Information about the task group developing the standard can be found in their [github repo](https://github.com/tdwg/cd).

# What is ARMS?
The AHED project, has been developing the [Astrobiology Resource Metadata Standard (ARMS)](https://ahed.nasa.gov/help/help-arms) to describe any astrobiology ‘resource’. An astrobiology resource is a type of electronic or physical artifact that is generated as a product of astrobiology research. 


***
# Structural Changes
## Reason(s) for Change Request [Tab rename]
### Status
* Funded - DEPLOYED (TEST)
* FMNH specific customisation
### Details
* Tab renamed to reflect change made by the standard interest group in 2023.

# Structural Changes
## Reason(s) for Change Request [Aud. Core Tab - version 2](https://drive.google.com/file/d/1AHMk50uSJvQ9zM4x3AoBKJsN78071nL2/view?usp=sharing)
### Status
* Funded - DEPLOYED (LIVE)
* FMNH specific customisation
### Details
* Module: emultimedia

## Reason(s) for Change Request [Related Resource Extension Tab](https://drive.google.com/file/d/1MAbZ4LQ9iCXDki2_W-eeBHczMJl-bXh9/view?usp=sharing)
### Status
* Funded - DEPLOYED (LIVE)
* Generic Tab available to all EMu clients
* FMNH specific customisation
* [Axiell-Ideas: Aha #22](https://emu.ideas.aha.io/ideas/EMU-I-22)

### Details
* Module: ecatalogue
* Rationalise existing Relationship Tab and fields for use in the [Terrestrial Parasite Tracker NSF Funded Project](https://drive.google.com/file/d/1RpjHP7PZoadhlVN_j6TY00gzuZqRNXhn/view?usp=sharing)

## Reason(s) for Change Request: [estandards module version 1](https://docs.google.com/document/d/180fR6qG7haDGJWQiBcXQr9mIuOvrsreU)

### Status
* Version 9
* Funded - In Development (Available to all EMu Clients)
* [Axiell-Ideas: Aha #48](https://emu.ideas.aha.io/ideas/EMU-I-48)
* [version 0](https://docs.google.com/document/d/1phsu87Ko553Hgtm79-x-ZG9Ev9vZ1ygTce3asQh2m1I) Status: DEPRECATED 2022
* * Rationale: Update and rationalise the [Darwin Core mapped fields](https://www.tdwg.org/standards/dwc/) in the catalogue fields to reflect the most recent ratified version of the Darwin Core standard.


### Details
Field structures and data entry workflows in collections management systems have traditionally been set up for day-to-day management of physical specimens and cultural resources. Over time the management of digital media has been added as a feature set as well. Development to accommodate these functions has by and large been done separately -- institution by institution and collection by collection. At the same time, the prolific creation of research datasets and media derived from the same collections, in formats that generally only suit the purpose of the publication for which it was created, means that downstream users of these data struggle to do so efficiently. Disparate datasets and formats also reduce the ability for data to be shared widely and accessed not only by researchers but by the peoples and cultures from whom they derive. In response to these FAIR data challenges, the biodiversity, cultural and informatics communities have developed many standards for the translation and sharing of data across domains into documented and stable formats.  Methods for mapping to one or more of these standards, and generating new datasets, as well as regularly updating previously published ones, are priorities for the museum community.

The development of a methodology in EMu that is flexible enough to accommodate both new and updates to existing standards in a timely fashion, is critical not only to an institution's ability to fulfill grants but also to its ethical responsibilities as custodians of collections and their data. 


## Reason(s) for Change Request [Darwin Core Tabs - version 1](https://drive.google.com/file/d/1IWo7TLWa1GrgMyUYdK_zM5C_48bdk3CI/view?usp=sharing)
Update and rationalise the [Darwin Core mapped fields](https://www.tdwg.org/standards/dwc/) in the catalogue fields to reflect the most recent ratified version of the Darwin Core standard.
### Status
* DEPRECATED 2022 - See estandards module
### Details
* Module: ecatalogue
* Remap to reflect updated Field Museum modules 
* Remove deprecated fields
* Include ratified fields
* Make provision for extensions
* Align tabs with Darwin Core classes for ease of use.
* Make then more universally applicable for searching.

# Legacy FMNH dwc mapping documentation
## By Date
* [2021 Master estandards mapping document](https://docs.google.com/spreadsheets/d/1Q5c6SVVMWqc14L-PHKWYheKTaSklWwkWW0OKt06fUck)
* [2019 Master dwc field list](https://docs.google.com/document/d/1laWUTR1IkwA8P6wPcTEWZ9qkulHc5mMNv9Q9ZeC1Lf8)
* [2018 EMu-Audubon Core Mapping](https://docs.google.com/spreadsheets/d/1ET4g6uCXSjWQTa6HPJIV2Qs7643tq8h_cAw_BPR_GAQ)
* [2017 ecatalogue DwC Data Standards change requests](https://docs.google.com/spreadsheets/d/1eru7T2ag3lTUYaRDKZe74I6o7vS_Z_IBFivqCdjBINg)
* [2007 dwc Mapping](https://docs.google.com/spreadsheets/d/1DmhJcuZG_tACLFy-5wmm8hAkq7tJz7Ce9a59BcbgMJI)
## Other
* [Logic for DwC Fields by Catalog](https://docs.google.com/spreadsheets/d/1zw17GmtELzfwaQdIKndob7PsSZWTsLhZdKxLXnH813g)
* [Oi/Penn/FMNH Cultural mapping](https://docs.google.com/spreadsheets/d/1SWHXGrV4XKWWFnhjDnoqfKdeotVBZqjj9XPYxz4tPAo)
* [Anthro ABCD EMu mapping](https://docs.google.com/spreadsheets/d/1YtxTxIJn-6EHVa8nNyzPNSWcXZ11t2iVDYCXFMENHBA)

