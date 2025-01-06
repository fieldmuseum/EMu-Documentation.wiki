# [FAQ](https://github.com/fieldmuseum/EMu-Documentation/discussions/categories/faqs?discussions_q=category%3AFAQs+label%3Aeconservation) | [Q&A](https://github.com/fieldmuseum/EMu-Documentation/discussions?discussions_q=label%3Aeconservation++) | [ISSUES](https://github.com/fieldmuseum/EMu-Documentation/issues?q=is%3Aissue+is%3Aopen+label%3Aeconservation)/[_closed_](https://github.com/fieldmuseum/EMu-Documentation/issues?q=is%3Aissue+label%3Aeconservation+is%3Aclosed)  | [LUTS](https://github.com/fieldmuseum/EMu-Documentation/tree/master/lookuplists/econservation) | [data cleanup](https://github.com/fieldmuseum/EMu-Documentation/issues?q=is%3Aissue+is%3Aopen+label%3A%22data+cleanup%22+label%3Aeconservation) | [Workflows](https://github.com/fieldmuseum/EMu-Documentation/wiki/econservation-workflows) | [STANDARDS](https://github.com/fieldmuseum/EMu-Documentation/wiki/admin-ESTABLISHED-STANDARDS#econservation)

# What does an econservation record represent? 
The conservation module records the condition and treatment of objects in the database related to their long term survival and conditions and  treatments pre, post and during Exhibition.

## Current Sub class Status
Subclassed?: **Yes**

***

## Tab Switching:
* Column Name: InfRecordType
* Lookup List: Conservation Record Type
* Tab switching: Yes

### User Group Name:  AnthroConservation
* Query Tabs: QryDscTab, QryCndTab, QryTrtTab, QryAnyTab, QryReqTab, QryObj2Tab, QryAnyTab, QryTasTab, QryNteTab, QryMedTab, QrySecTab, QryAdmTab
* Edit Tabs: AllDscTab, AllCndTab, AllTrtTab, AllAnyTab, AllReqTab, AllObj2Tab, AllAnyTab, AllTasTab, AllNteTab, AllMedTab, AllSecTab, AllAdmTab

### Default: 
**InfRecordType (Conservation Record Type: 1)**

#### Condition, Condition Report
* Query Tabs:
* Edit Tabs: NEW TAB: “Conservation Media”

#### Loan Condition 
(all 4)
* Query Tabs:
* Edit Tabs:

#### Loan Report
* Query Tabs:
* Edit Tabs:

#### Condition Check
* Query Tabs: 
* Edit Tabs: NEW TAB: Conservation Media; NEW TAB Checks
* AllObj2Tab, AllDscTab, AllCndTab, AllTrtTab, AllRecTab; AllAnyTab (Examination)
* Preparation
* Tabs (Query and Edit same): AllObj2Tab, AllTrtTab, AllAccTab, AllDscTab, AllTasTab, AllNteTab, AllMedTab, AllSecTab, AllAdmTab, 

#### Treatment Report
* Query Tabs:
* Edit Tabs:  NEW TAB: “Conservation Media”

#### Proposal
* Tabs(Query and Edit same): AllObj2Tab, AllProTab, AllDscTab, AllCndTab, AllFinTab, NEW Conservation Media, AllTasTab, AllNteTab, AllMedTab, AllSecTab, AllAdmTab


## Record Types:

* **Analysis Report** - A description of a test run on an object to determine presence or absence of specific attributes (chemicals, eg arsenic etc.)
* **Treatment Report** - A description of the treatments an object has undergone during the process of conservation.
* **Loan Condition Report** - A formal report of the condition of an object of concern
* **Loan Condition Report - Incoming** - A formal report of the condition of an object of concern during the incoming leg of an Exhibit or Loan.
* **Loan Condition Report - Outgoing ** - A formal report of the condition of an object of concern during the outgoing leg of an Exhibit or Loan
* **Loan Condition Report - Returning** - A formal report of the condition of an object of concern upon return of an Exhibit or Loan 
* **Loan Condition Report - During** - A formal report of the condition of an object of concern during an Exhibit or Loan 
* **Preparation** - Documents the procedure used to extract fossils from their matrix.
* **Condition Check** - A description of the current condition of the object.  Includes any damage or degradation to the object.

## Record Structure: 
**_Parent/Child->Hierarchical;_** Is a special case of a Parent/Child: Here there is a parent/child relationship inherent to the nature of the record and its data.The record itself inherits data from its parent and or there any logic that changes data, based on the presence of a parent/child attachment. 


***

## Fields
### Mandatory
* InfConservator_tab
* InfRecordDate (When InfRecordType <> Preparation)
* InfRecordType
* ObjObjectsConserved_tab(When InfRecordType <> Preparation)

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
### Create Child Record
**Purpose**:  Create a new child conservation record. For example if you do subsequent condition checks after a baseline condition check has been carried out.


***
## Summary String(s)
Requests and updates to the summary string should be submitted as issues and tagged `econservation`. When approved they should be documented in structural changes.

### Default
ObjObjectsConserved_tab [DarCatalogNumber +” “ + DarRelatedInformation + “ “ + DarScientificName] + “-” + InfRecordType  + “ [“ + InfRecordDate + “]”
> e.g.(irn 24237) 20737 -- gauntlets -- Condition Report [8/20/1996]

### InfRecordType = “Condition Check”

ObjObjectsConserved_tab [DarCatalogNumber +” “ + DarRelatedInformation + “ “ + DarScientificName] + “-” + InfRecordType  + “ [“ + InfRecordDate + “ Checked: “ + (Most recent date in New Field “Date Checked”/New Checks Tab) + “]”


***

# STRUCTURAL CHANGES: Rationale
## Reason(s) for Change Request
### Status
* Version 5.1
* Funded - In Live
* FMNH Specific customisation

## Details

