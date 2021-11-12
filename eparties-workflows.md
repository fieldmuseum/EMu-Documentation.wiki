# What are recommended/required fields for a Party record?
## Mandatory
- **NamSource**
## Others
- Depends on the Party type (NamPartyType value)
- See Example records in Structural Changes

# How/What/When to Retire (security) records?
Records whose status is “Retired” (on the Security tab) are intended to be taken out of use or ultimately deleted. (i.e., “Retired” does not indicate that the person represented by the party record is themselves retired or deceased)

# How to handle “et al.”
Only when multiple (more than 2) individuals are unknown should the “et al.” Party record (irn 5645) be attached in collector, author or other party-attachment fields.

# How to enter a Collaboration record?
Attach individuals to “ColCollaboratorsRef_tab” - this makes the record searchable by individuals. Do not use “ColCollaborationName” as a shortcut for this.

When it’s necessary to create an address for a Collaboration (multi people from the same Organization or Company) attach an Address type record with all of the information for all of the associated parties and mark as Preferred, as you would for a Party type record.

ColCollaborationName conventions for Expeditions:
- Field Museum Expeditions will be recorded in historical detail in Events, but will exist as a Collaboration record in Parties where the word “Expedition” will appear in the ColCollaborationName field.  The Parties record will be attached to the corresponding Events record with role Expedition.
