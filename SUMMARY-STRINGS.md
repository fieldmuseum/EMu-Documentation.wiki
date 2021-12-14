# enarratives
Requests and updates to the summary string should be submitted as issues and tagged `enarratives`. When approved they should be documented in structural changes.
## Default

NarTitle + “: “ + SumSubtitle + DesPurpose + “ - “ + NarDate0(1) + “ [“ + EveEventsRef_tab(1).EveEventNumber 

If EveEventsRef_tab.EveEventNumber NOT=EveEventsRef_tab.EveShortName + “: “ + EveEventsRef_tab.EveShortName + “]”

    e.g.(6377) Plants Biabo Cordillera Azul, Inventory - 2000 [RI-2]
    e.g. (2294) Exhibit Label - Catalog No. : 125985, Exhibition - 2015 [EX-1921.1: Old China Hall]


Other(s):

## Other(s): None

***

# eparties
Requests and updates to the summary string should be submitted as issues and tagged `eparties`. When approved they should be documented in structural changes.

## Default
Summary String = “[“ + NamPartyType + “] “ + NamFullName  +  “ : “  +  NamOrganization

	e.g.(irn 175266) = [Person] Dr. Caleb D. McMahan : Field Museum of Natural History - Fishes


## Party Type (NamParType)
### = Address 
Summary String =  “[“ + NamPartyType + “] “ +  AddPostStreet + “, “ + AddPostCity + “, “ + AddPostState + “, “ + AddPostCountry

	e.g. (irn 204848) = [Address] P.O. Box 281, North Newton, KS, U.S.A

### = Person
Summary String = NamFullName  +  “ : “  +  NamOrganization + “ - “ + NamDepartment

	e.g. (irn 7124) = Ms Sharon D. Grant : Field Museum of Natural History - Technology

### = Organization
Summary String = NamOrganization + “ - “ + NamDepartment

	e.g. (irn 199177) = University of Guelph - Biodiversity Institute of Ontario

### = Cultural Group
Summary String = NamOrganization

	e.g., (irn 1827) = Mohegan Indian Tribe of Connecticut

### = Collaboration
Summary String = ColCollaborationName

	e.g. (irn 199889) = RI-30 Team

***

# esites
Requests and updates to the sunmary string should be submitted as issues and tagged `esites`. When approved they should be documented in structural changes.

## Default
PolContinent + “, “ + PolPD1 +  “ (“ + NEW FIELD Current NameRef.PolPD1 + “), ” + PolPD2  + “, “ + PolPD3 + “, “ + LocIslandGrouping + ”: “ + LocPreciseLocation 

if LatCentroidLatitude0 OR LatCentroidLongitude0 is not NULL 

THEN + “ [LL], “

if MapTRSTownship_tab is not NULL 

THEN + “ [TRS], “

If PolPD1 = LocIslandGrouping OR LocIslandName DO NOT display PolPD1

If PolPD1 = United States of America THEN Replace with USA

	e.g.(444953) - North America, USA, Indiana, Lake Co.: Gary, Portage Quadrangle. [LL] [TRS]
	e.g. (587388) - Africa, Rhodesia (Zimbabwe)


## Record Classification (SitRecordClassification) 
### = Aquatic
 	
“[“+ SitSiteNumber +“] ” + LocOcean_tab + “, “ + PolContinent + “, “ +  PolPD1 + “ (“ + NEW FIELD Current NameRef.PolPD1 + “), “ + LocIslandGrouping + “, “ + LocIslandName + “: “ + LocPreciseLocation 

if LatCentroidLatitude0 OR LatCentroidLongitude0 is not NULL 

THEN + “ [LL], “

if MapTRSTownship_tab is not NULL 

THEN + “ [TRS], “

If PolPD1 = LocIslandGrouping OR LocIslandName DO NOT display PolPD1

	e.g.(577528) - [MW96-1] Pacific Ocean, Oceania, Vanuatu, Erromango: Dillon's Bay, 2 km along shore southwest of village


### = Cultural

Default summary string (comma = primary separator except for site number which is enclosed by parentheses):

CulCulturalRegion + “, “ + LocSpecialGeographicUnit_tab + “, “ + LocIslandGrouping + “, “ + LocIslandName + “, “ + PolPD1 “ (“ + NEW FIELD Current NameRef.PolPD1 + “), “ + PolPD2 + “, “ + PolPD3 + “, “ + PolPopn + “, “ + LocNearestNamedPlace_tab +  “, [“ + SitSiteName_tab + “ - “ + SitSiteNumber + “]: “ + LocPreciseLocation

if LatCentroidLatitude0 OR LatCentroidLongitude0 is not NULL 

THEN + “ [LL], “

if MapTRSTownship_tab is not NULL 

THEN + “ [TRS], “

If PolPD1 = LocIslandGrouping OR LocIslandName DO NOT display PolPD1


	e.g. (427850) - Pacific, Micronesia, Marianas Islands, Saipan Island, Laulo I: below rock next to Latte 9, .9' below present ground level

	e.g. (429314) - Pacific, Melanesia, Solomon Islands, San Cristobal Island, Melanesia


### = Terrestrial
	
“[“+ SitSiteNumber +“] ” + PolContinent + “, “ + PolPD1 + “ (“ + NEW FIELD Current NameRef.PolPD1 + “), “ + PolPD2 + “, “ + PolPD3 + “, “ +  LocIslandGrouping + “, “ + LocIslandName + “, “ +

If metres entered originally:
If LocElevationASLFromMt = LocElevationASLToMt 

LocElevationASLFromMt 

Else LocElevationASLFromMt + “-” + LocElevationASLToMt + “m: ”
	
If feet entered originally:
	If LocElevationASLFromFt = LocElevationASLToFt 

		LocElevationASLFromFt

Else LocElevationASLFromFt + “-” + LocElevationASLToFt + “ft: ”

THEN + LocPreciseLocation

if LatCentroidLatitude0 OR LatCentroidLongitude0 is not NULL 

THEN + “ [LL], “

if MapTRSTownship_tab is not NULL 

THEN + “ [TRS], “

If PolPD1 = LocIslandGrouping OR LocIslandName DO NOT display PolPD1

 
	e.g. (303509) - [BS-2462] North America, Panama, Bocas del Toro, 1490m: Cerro Colorado cloud for., Qda. 3w

	(302421) - [BS-1510] North America, Dominican Republic, La Vega, West Indies: PN. A. Bermudez, Cienaga [LL], 1000m

	(42599) - [Myr-2677] North America, U.S.A., Michigan, Shiawassee: Sawyer Drain, Chipman Road, 4 mi N Owosso [LL], [TRS]






