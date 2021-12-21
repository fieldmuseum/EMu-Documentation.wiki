# Useful Master Records
[Googledoc workflow](https://docs.google.com/document/d/1RATk4HSMGNH5fRBHxRkfk6PLGJfLucmxL3DMxjSTkOM/edit#heading=h.v4hdf7j0bwcw)

***

# How to make a new Party record
[Googledoc workflow](https://docs.google.com/document/d/1RATk4HSMGNH5fRBHxRkfk6PLGJfLucmxL3DMxjSTkOM/edit#heading=h.q9uojfap8km6)

***

# Workflows by Record Type

## Person records
[Googledoc workflow](https://docs.google.com/document/d/1RATk4HSMGNH5fRBHxRkfk6PLGJfLucmxL3DMxjSTkOM/edit#heading=h.hgkbn3yol3m4)

## Organisation records
[Googledoc workflow](https://docs.google.com/document/d/1RATk4HSMGNH5fRBHxRkfk6PLGJfLucmxL3DMxjSTkOM/edit#heading=h.3xzzygsb73y4)

## Collaboration records
[Googledoc workflow](https://docs.google.com/document/d/1RATk4HSMGNH5fRBHxRkfk6PLGJfLucmxL3DMxjSTkOM/edit#heading=h.f80pjdh39b10)

## Cultural Group records
When/Why to Use a Cultural Group Record Record
- To set up Repatriation-related events
- To use the Collaboration tab to document coalitions of tribes/nations
[Googledoc workflow](https://docs.google.com/document/d/1RATk4HSMGNH5fRBHxRkfk6PLGJfLucmxL3DMxjSTkOM/edit#heading=h.89ltb9778ujg)

## Address records
[Googledoc workflow](https://docs.google.com/document/d/1RATk4HSMGNH5fRBHxRkfk6PLGJfLucmxL3DMxjSTkOM/edit#heading=h.skzpu8vn10yt)

***

# What are recommended/required fields for a Party record?
## Mandatory
- **NamSource**
## Others
- Depends on the Party type (NamPartyType value)
- See Example records in Structural Changes

***

# How/What/When to Retire (security) records?
Records whose status is “Retired” (on the Security tab) are intended to be taken out of use or ultimately deleted. (i.e., “Retired” does not indicate that the person represented by the party record is themselves retired or deceased)

***

# How to handle _et al._
Only when multiple (more than 2) individuals are unknown should the “et al.” Party record (irn 5645) be attached in collector, author or other party-attachment fields.

***

# How to enter a Collaboration/Consortium/Group record?
Attach individuals to “ColCollaboratorsRef_tab” - this makes the record searchable by individuals. Do not use “ColCollaborationName” as a shortcut for this.

When it’s necessary to create an address for a Collaboration (multi people from the same Organization or Company) attach an Address type record with all of the information for all of the associated parties and mark as Preferred, as you would for a Party type record.

ColCollaborationName conventions for Expeditions:
- Field Museum Expeditions will be recorded in historical detail in Events, but will exist as a Collaboration record in Parties where the word “Expedition” will appear in the ColCollaborationName field.  The Parties record will be attached to the corresponding Events record with role Expedition.



See also [Googledoc workflow](https://docs.google.com/document/d/1RATk4HSMGNH5fRBHxRkfk6PLGJfLucmxL3DMxjSTkOM/edit#heading=h.f80pjdh39b10)

***

# Where to put information about collecting specialites/regions of interest. 
Specialities/regions/topics or interest for a person or organisation are recorded in the Specialities field on the Roles tab and in a more narrative format on Biography tab.

A persons job title belongs on the Associations tab.

***

# How to document a Person’s institutional affiliation history and address changes
In the Person record’s Associations tab:

- Attach to one or more Organisation and/or address records.
- Include dates in the start and end fields
- Include job titles in the role field.
-- See also 'Specialities workflow"
- Indicate the current position by setting Preferred = Yes
- - If someone is affiliated with multiple institutions/organizations, set preferred = "Yes" only for the associated organization that represents their physical address / for shipping.
- - If you detach the Preferred associated Organisation, the values in the Person’s Address and Organisation fields will not erase. You either have to attach a replacement Preferred Organisation/Address record, or delete the fields manually.
(from Structural Changes / AllAssTab Notes)
- If documenting a Transaction, attach the Person’s Address record directly to the Transaction record/s.  
- - Use the Address record that is accurate for the time period of the Access/Loan.  This ensures that the correct address will remain with the access/loan even if the person moves over time.
- - Attach the Address in the Received from [AccReceivedFromRef_tab] and Credit to [AccCreditToRef_tab] fields in Accessions, or the Institution [TraInstitutionRef] field in Loans.



