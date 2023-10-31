# STRUCTURAL CHANGES LOCKED 
| Client Information | Server Information | Texpress | TexAPI |
| --- | --- | --- | --- |
| 5.1 (2306021)] | --- | --- | --- |

# STRUCTURAL CHANGES IN PROGRESS
| Client Information | Server Information | Texpress | TexAPI |
| --- | --- | --- | --- |
| 9.0 (2309051) | 9.0 (2309051) | 11.0.2 | 6.0.019 |

***

# FIXED in TEST - [Version 5.1 (2306021)]
| Ticket  | Table | Description | Version | Notes | Tester | Date | Status | 
| --- | --- | --- | --- | --- | --- | --- | --- |
| FMNH-404 | ecatalogue | FMNH: ecatalogue Preps/Parts/Phenology still creating extra rows | 5.1 (2306021) | removed from FMNH-398, elevated to its own ticket | JJ | 2023-june-15 | BROKEN 6301 |

***


# FIXED in TEST- [Version 5.1 (2306301)]
| Ticket  | Table | Description | Version | Tester | Date | Status | 
| --- | --- | --- | --- | --- | --- | --- |
| IN00121052 | esites | aquatic summary string missing Freshwater fields. See also See JIRA-355 | 5.1 (2306301) | KW | 2023-july-3 | In-Progress |
| IN00169406 | esites | FMNH: add PolPopn to all summaradata in esites | 5.1 (2306301) | KW | 2023-july-3 | In-Progress |
| FMNH-406 |  ecatalogue | FMNH: ecatalogue - PriIDHistory is not correct | 5.1 (2306301) | KW | 2023-july-3 | In-Progress |

***


# FIXED in TEST- [Version 5.1 (2306021)]
| Ticket  | Table | Description | Version | Status | Tester | Date |
| --- | --- | --- | --- | --- | --- | --- |
| IN00146132 | efmnhrepatriation | FMNH: efmnhrepatriation increase table size | 5.1 (2301101) | FIXED | SG | 2023-june-06 |
| IN00165004 | ecatalogue | FMNH: ecatalogue GeoPhysDescription text field does not wrap | 5.1 (2301101) | FIXED | SG | 2023-june-06 |
| FMNH-401 | ecatalogue | FMNH: QryProTab not resizing correctly | 5.1 (2301101) | FIXED | SG | 2023-june-06 |
| FMNH-402 | ecatalogue | FMNH: AllCatGTab resizing issue (in test) | 5.1 (2301101) | FIXED | SG | 2023-june-06 |
| FMNH-403 | efmnhrepatriation | FMNH: Resizing issue in efmnhrepatriation module | 5.1 (2301101) | FIXED | SG | 2023-june-06 |
| FMNH-180 | exhibitobject | FMNH exhibitobject: Exhibition Objects - Original Cat # not showing | 5.1 (2301101) | FIXED | KW | 2023-june-07 |
| IN00172209 | emultimedia | FMNH: emultimedia rename tab -> Audiovisual Core | 5.1 (2301101) | FIXED | KW | 2023-june-09 |
| FMNH-374 | emultimedia | FMNH: S_C_3_1 - emultimedia: Ref# 311, 314, 315, 316 - AudVernacularName | 5.1 (2301101) | FIXED | KW | 2023-june-09 |
| IN00155233 | eparties | FMNH eparties: merging attaches synonyms that prevent deletion | 5.1 (2012281) | FIXED | KW | 2023-june-09 |
| IN00157333 | eparties | FMNH - mislabelled Cited/Taxonomic group-box in eparties | 5.1 (2302101) | FIXED | KW/JJ | 2023-june-09 |
| FMNH-398 | ecatalogue | [Proposed development to incorporate specimen and part schemas into a unified schema - Testing Notes](https://docs.google.com/document/d/1ClcZqEb8xu209z5IXuDEZ8sKHergKhAl7vn1iedL2gI/edit?usp=sharing) 1 Outstanding (v 2301101) issues are now in ticket | 5.1 (2302101) | New Tickets created |  JJ | 2023-jun-9 |
| FMNH-405 | ecatalogue | FMNH: ecatalogue - searching for non-numeric values in MeaMeasurementNumberValue_tab | 5.1 (22306021) |  This is normal EMu behavior | JJ | 2023-june-9 |
***

# FIXED in TEST - [Version 5.1 (2302101)]
| Ticket  | Table | Description | Version | Status | Tester |
| --- | --- | --- | --- | --- | --- |
| FMNH-285 | efmnhrepatriation | FMNH: S_C_1 - efmnhrepatriation: Ref# 38 (consultations summary strings) | 5.1 (2301101) | RESOLVED IN TEST | KW |
| FMNH-187 | efmnhtransactions | FMNH efmnhtransactions: / Loan Return table rows | 5.1 (2301101) | RESOLVED IN TEST | jj |
| FMNH-400 | esites| FMNH esites: UTM calculation of centroid (DD and DMS) only shows zeros | 5.1 (2301101) | RESOLVED IN TEST| SG/JJ | 2023-jan-29 |
| FMNH-231 | ecatalogue | FMNH: ecatalogue - MulHasMultimedia (QrySpeRRCTab) search field not working | 5.1 (2301101) | RESOLVED IN TEST | SG | 2023-feb-14 |
| FMNH-230 | ecatalogue | FMNH: ecatalogue - IdeTaxonRef_tab displays wrong name on AllSpeRRCTab | 5.1 (2301101) | RESOLVED IN TEST | SG | 2023-feb-14 |
| FMNH-247 | ecatalogue | FMNH: ecatalogue - Search building incorrectly for field MeaMeasurementNumberValue_tab | 5.1 (2301101) | RESOLVED IN TEST | SG - 2023-feb-14 |
| FMNH-394 | efmnhrepatriation | FMNH: efmnhrepatriation IntOrganisation_tab & Dept. autofill issue | 5.1 (2211081) | RESOLVED IN TEST | KW |
| IN00141566 | erights | FMNH erights: RigOtherNumber field mislabelled on query tab | 5.1 (2208041) | RESOLVED IN TEST | SG |
| IN00141565 | ecatalogue | FMNH: ecatalogue provenience esites link | 5.1 (2208041) | RESOLVED IN TEST | SG |
| IN00126140 | esites | FMNH Sites lookup list duplication | 5.1 (2208041) | RESOLVED IN TEST | SG |
| IN00119653 | efmnhtransactions | FMNH: efmnhtransactions increase rows in object table | 5.1 (2208041) | RESOLVED IN TEST | SG |
| IN00099491 | eexhibitobject | FMNH: eexhibitobject StaDayOne search field mismapped | 5.1 (2208041) | RESOLVED IN TEST | SG |
| SR00084502 | eexhibitobject | FMNH: eexhibitobjects now allows you to insert records | 5.1 (2208041) | RESOLVED IN TEST | SG |
| FMNH-215 | emultimedia | FMNH - emultimedia AllExhTab - open attachment button missing | 5.1 (2208041) | RESOLVED IN TEST | SG |
| FMNH-355 | esites | FMNH: S_C_1 - esites: Ref# 130. Aquatic Summary Update | 5.1 (2208041) | RESOLVED IN TEST | SG |
| IN00141565 | ecatalogue | FMNH: ecatalogue search field not returning values | 5.1 (2208041) | RESOLVED IN TEST | SG |
| IN00128052 | eevents | FMNH - error in Events, Objects tab, Notes field | 5.1 (2208041) | RESOLVED IN TEST | KW |
| IN00101441 | emultimedia | FMNH - AudAccessURI / case-sensitive logic | 5.1 (2208041) | RESOLVED IN TEST | KW |
| IN00058313 | etaxonomy | FMNH: etaxonomy Confidence field inappropriately saves | 5.1 (2208041) | RESOLVED IN TEST | SG |
| IN00113197 | esites |  FMNH: esites current name/synonomy functionality does not give prompts/ create synonyms | 5.1 (2208041) | RESOLVED | |
| IN00142522 | ecatalogue | Fields disappearing (CatDepartment field disappearing from the AllCatATab tab and the field CatCatalogSubset becomes readonly) for Anthro Groups | 5.1 (2208041) | RESOLVED Registry | JJ |
| FMNH-254 | esites | 2019 EMu Dev.- esites - AllLatTab : UTM Zone, Auto-fill UTM | (v. 2211081) | RESOLVED IN TEST | SG |
| IN00140512 | etaxonomy | Incorrect Value is autogenerating in etaxonomy rank field instead of Infraorder | (v. 2211081) | RESOLVED IN TEST | JJ |
| IN00147072 | ecatalogue, efmnhtransactions, efmnhrepatriation, enhmstratigraphy | FMNH: Missing date field icons on Admin tab. | (v. 2211081) | RESOLVED IN TEST | SG |
| FMNH-395 | ecatalogue | FMNH: ecatalogue Paleo Darwin Core fields scrambled. | | RESOLVED IN TEST + REFRESH DATA | SG | 
| FMNH-398 | IN PROGRESS - ecatalogue | [Proposed development to incorporate specimen and part schemas into a unified schema - Testing Notes](https://docs.google.com/document/d/1ClcZqEb8xu209z5IXuDEZ8sKHergKhAl7vn1iedL2gI/edit?usp=sharing) 1 Outstanding | v 2301101 issues are now in ticket | Mostly RESOLVED + REFRESH DATA[?] | JJ | 
| FMNH-393 | esites | FMNH esites - SynAuthorityRef_tab (etaxonomy field) error in esites | | RESOLVED IN TEST + UPDATE REGISTRY| SG | 
| FMNH-223 | ecatalogue | FMNH: ecatalogue BotanySQS tab erroneously appearing | | RESOLVED IN LIVE + UPDATE REGISTRY | SG | 
| FMNH-246 | deployed - esites | 2019 EMu dev. - sites - Summary Data : LocPreciseLocation | | RESOLVED IN TEST - COMPLETE - LEGACY (from JIRA-256) | SG |
| FMNH-232 | deployed - esites| 2019 EMu Dev. - esites - Class: Political tab : PD2, PD3 Autofill | | RESOLVED IN TEST - COMPLETE - LEGACY (from JIRA-256)| SG |
| FMNH-239 | deployed - esites | 2019 EMu Dev. - esites - Class: Political tab : Currently Accepted Fields | | RESOLVED See IN00113197 - COMPLETE - LEGACY (from JIRA-256) | SG |
| FMNH-245 | deployed - esites | 2019 EMu dev. - sites - Mapping Tab : Functionality | | RESOLVED IN TEST - COMPLETE - LEGACY (from JIRA-256)| SG |
| FMNH-243 | deployed - esites | 2019 EMu dev. - sites - Synonym Tab : Functionality | | RESOLVED See IN00113197 - COMPLETE - LEGACY (from JIRA-256) | SG |
| FMNH-251 | deployed - eevents | 2019 EMu dev. - events - Transactions Tab : Functionality | | RESOLVED IN TEST - COMPLETE - LEGACY (from JIRA-256)| SG |
| FMNH-257 | deployed - eevents | 2019 EMu dev. - eevents - Objects Tab : Clone Tool | | RESOLVED IN TEST - COMPLETE - LEGACY (from JIRA-256)| SG |
| FMNH-252 | deployed - emultimedia | 2019 EMu dev. - emultimedia- Audubon Tab : 'Derived From' logic | | RESOLVED IN TEST - COMPLETE - LEGACY (from JIRA-256) | SG |
| FMNH-253 | deployed - emultimedia | 2019 EMu dev. - emultimedia- Characteristics Tab : Field Types | | RESOLVED IN TEST - COMPLETE - LEGACY (from JIRA-256)| SG |
| FMNH-255 | deployed - econservation | 2019 EMu dev. - econservation - Checks Tab : Summary Strings | | RESOLVED IN TEST - COMPLETE - LEGACY (from JIRA-256)| SG |
| FMNH-248 | deployed - econservation | 2019 EMu dev. - conservation - Checks tab : Functionality | | RESOLVED IN TEST - COMPLETE - LEGACY (from JIRA-256)| SG |
| FMNH-249 | deployed - econservation | 2019 EMu dev. - conservation - Checks tab : Event; Loan; Transaction Logic | | RESOLVED IN TEST - COMPLETE - LEGACY (from JIRA-256)| SG | 
| FMNH-250 | deployed - econservation | 2019 EMu dev. - conservation - Proposal tab : Estimated Hours Min and Max | | RESOLVED IN TEST - COMPLETE - LEGACY (from JIRA-256)| SG |
| FMNH-307 | abandoned - emultimedia | 2019 EMu dev. - SupTXTXML_tab not displaying text for supp text files or image file metadata | | ABANDONED | KW |
| FMNH-308 | abandoned - emultimedia | 2019 EMu dev. - SupTXTXML_tab functionality | | ABANDONED | KW |
| FMNH-156 | Open - ecatalogue | FMNH: ecatalogue Anthropology Accession year not remaining | RESOLVED PENDING DATA REFRESH | SG | |
| [zendesk46394](https://fieldmuseum.zendesk.com/agent/tickets/46394) | Resolved | Cataloging Module Measurements Tab | | ED | |

***

# STILL OPEN
| Ticket  | Table | Axiell status | Description | Notes | Tester | Date Last Mod | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [FMNH-439](https://jira.axiell.com/browse/FMNH-438)  | etaxonomy | NEXT RELEASE | FMNH: etaxonomy AllPhyTab - Dana Number/ScientificName logic for minerals | release created after v9(2310251) | SG | 31 Oct 2023 | OPEN |
| [FMNH-426](https://jira.axiell.com/browse/FMNH-426) | emultimedia  | FIXED | FMNH: emultimedia AllAudTab - AudRelatedProjectCodes is not autofilling | This is fixed in v9(2309051) | SG | 30 Oct 2023 | OPEN |
| [FMNH-428](https://jira.axiell.com/browse/FMNH-428) | emultimedia | NEXT RELEASE | FMNH: emultimedia AllAudTab - Collection Catalog and Department values not refreshing properly | release created after v9(2310251) | SG | 30 Oct 2023 | OPEN |
| [IN00187953](https://customer.hornbill.com/axiell/servicemanager/request/view/IN00187953/) | ecatalogue | New | Stratigraphy missing from Global Replace | ZD#65810 | SG | 1 Sep 2023 | Open |
| [FMNH-413](https://jira.axiell.com/browse/FMNH-413) | enarratives | DEPLOYED IN TEST| Decimal places in the StaValue_tab field are not consistently applied. | latest test saves correctly  | SG | 31 July 2023 | OPEN |
| [FMNH-416](https://jira.axiell.com/browse/FMNH-416) | enarratives | DEPLOYED IN TEST | Missing fields from Related objects multivalued table | 9 (230831) | SG | 31 July 2023 | OPEN |
| [FMNH-417](https://jira.axiell.com/browse/FMNH-417) | enarratives | DEPLOYED IN TEST | Change from text field to URL | 9 (230831) | SG | 31 July 2023 | OPEN |
| [FMNH-414](https://jira.axiell.com/browse/FMNH-414) | enarratives | DEPLOYED IN TEST | DesRecordsGroupName_tab should display the module name not the name of the group | 9 (230831) | SG | 31 July 2023 | OPEN | 
| [FMNH-415](https://jira.axiell.com/browse/FMNH-415) | enarratives | DEPLOYED IN TEST |  AllDesTab - Audience lookup list | 9 (230831) | SG | 31 July 2023 | OPEN | 
| [FMNH-420](https://jira.axiell.com/browse/FMNH-420) | enarratives | DEPLOYED IN TEST |  irn field does not display the actual irn | 9 (230831) | SG | 31 July 2023 | OPEN | 
| [FMNH-423](https://jira.axiell.com/browse/FMNH-423) | enarratives | DEPLOYED IN TEST |  test report all fields report throws the error | 9 (230831) | KW | 31 July 2023 | OPEN | 
| [FMNH-419](https://jira.axiell.com/browse/FMNH-419) | enarratives | DEPLOYED IN TEST |  List View includes fields we don't have | 9 (230831) | KW | 31 July 2023 | OPEN | 
| [FMNH-408](https://jira.axiell.com/browse/FMNH-408) | enarratives | DEPLOYED IN TEST |  Collection event category level 1-2 lookup list | 9 (230831) | SG | 05 July 2023 |OPEN | 
| IN00086355 | esites | | >249 Lat/Long values hangs client | 5.1 (2301101) | still hangs instead of error msg for csv-import or front-end edits | SG | 2023-june-06 | On Hold |
| IN00166196 | ecatalogue | | FMNH: ecatalogue Events fields search error | 5.1 (2301101) | TexAPI Error. The Texql statement requires too much memory. (Number -199) | SG | 2023-june-07 | On Hold |
| FMNH-380 | emovements/eevents | OPEN | FMNH: emovements Refreshing data | NOT RESOLVED | SG | | On-HOLD |
| FMNH-265 | emultimedia | IN PROGRESS | FMNH: S_C_1 - emultimedia: Ref# 74 - Restrictions on Image formats | NOT RESOLVED | SG | | On-HOLD |
| IN00135386 | ecatalogue | Open | PriStatus and PriLoanStatus not generating data as excpected in ecatalogue | NOT RESOLVED | JJ |2023-jan-17 | Check-JJ |
| IN00143266 | egroups | Open | Task notifications are not sent from Groups module | NOT RESOLVED | JJ | 2023-jan-19 | On-HOLD |
| IN00131643 | | Open | FMNH EMu XML exports & xml-schema issues | | KW | | On-HOLD |
| SR00135555 | emultimedia | Open | FMNH - How to search for values with spaces in the MulIdentifier field? | | KW | | On-HOLD |
| IN00157477 | eevents | Open | FMNH: Events Clone Tool errors | NOT RESOLVED  | SG | | On-HOLD |
| IN00085036 | eevents | IN PROGRESS | FMNH - eevents sort/scrambling on AllAttTab (users can still sort/drag/drop rows in the table; status & notes can still scramble -- e.g. test event irn 850 [1-orig](https://raw.githubusercontent.com/fieldmuseum/EMu-Documentation/master/Screenshots/event850_drag_drop_1_orig.png) / [2-edit](https://github.com/fieldmuseum/EMu-Documentation/blob/master/Screenshots/event850_drag_drop_2_edit.png?raw=true) / [3-post-save](https://raw.githubusercontent.com/fieldmuseum/EMu-Documentation/master/Screenshots/event850_drag_drop_3_save.png))  | NOT RESOLVED | KW | 2023-jan-12 | On-HOLD |
| IN00144331 | eevents | Open | FMNH - eevents View/Detach Media grayed out | NOT RESOLVED | KW | 2023-jun-09 | On-HOLD |

***

# DEPLOYED TO CURRENT LIVE ENVIRONMENT
| Ticket  | Table | Axiell status | Description | Notes | Tester | Date Last Mod | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [FMNH-19](https://jira.axiell.com/browse/FMNH-19) | ecatalogue | DEPLOYED | FMNHL: Duplicate multimedia attachments | Delivered to test environment on Nov 16, 2020. | SG | 21-aug-2023 | deployed |
| [FMNH-206](https://jira.axiell.com/browse/FMNH-206) | efmnhrepatriation | DEPLOYED | FMNH - problem in VisVisitSummary (efmnhrepatriation) add scroll | Delivered to test environment on Nov 16, 2020. | SG | 21-aug-2023 | deployed |
| [FMNH-205](https://jira.axiell.com/browse/FMNH-205) | efmnhrepatriation  | DEPLOYED | FMNH - ResVisitDescription0 wrap text | This looks good in live in v5.1.(2012281) | KW | 06-feb-2021 | DEPLOYED |
| [FMNH-207](https://jira.axiell.com/browse/FMNH-207) | efmnhrepatriation  | DEPLOYED | FMNH - button display problem on AllObjTab (efmnhrepatriation) | Thanks – This looks good in 5.1(2012281) | KW | 06-feb-2021 | DEPLOYED |
| [FMNH-203](https://jira.axiell.com/browse/FMNH-203) | esites| DEPLOYED | distinction between original & autocalculated field/values | These are the correct fields and I can see them. | JJ | 24-sep-2021 | DEPLOYED |
| [FMNH-218](https://jira.axiell.com/browse/FMNH-218) | efmnhtransactions | DEPLOYED | FMNH - TraDirection mislabeled in Report & Sort menus | These are the correct fields and I can see them. | SG | 21-aug-2023  | DEPLOYED |
| [FMNH-219](https://jira.axiell.com/browse/FMNH-219) | ecatalogue| DEPLOYED | FMNH - ecatalogue AllMea1Tab resizing issue | Thanks - This looks good now in v5.1(2012281) | KW | 06-feb-2021  | DEPLOYED |
| [FMNH-223](https://jira.axiell.com/browse/FMNH-223) | ecatalogue| DEPLOYED | FMNH: BotanySQS tab erroneously appearing | Thanks - This looks good now in v5.1(2012281) | SG | 21-aug-2023  | DEPLOYED |
| [FMNH-221](https://jira.axiell.com/browse/FMNH-221) | ecatalogue| DEPLOYED | pdates for FMNH-221: FMNH - Multimedia files in Exports | Yes – this is resolved now – Many thanks | KW | 21-aug-2023  | DEPLOYED |


