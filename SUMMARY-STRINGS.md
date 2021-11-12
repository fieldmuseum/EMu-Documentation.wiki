# eparties
## Default: [UPDATED]
Summary String = “[“ + NamPartyType + “] “ + NamFullName  +  “ : “  +  NamOrganization

e.g.(irn 175266) = [Person] Dr. Caleb D. McMahan : Field Museum of Natural History - Fishes
Other(s):  

## [NEW]  Where NamParType = “Address”, 
Summary String =  “[“ + NamPartyType + “] “ +  AddPostStreet + “, “ + AddPostCity + “, “ + AddPostState + “, “ + AddPostCountry

e.g. (irn 204848) = [Address] P.O. Box 281, North Newton, KS, U.S.A

## [UPDATED]  Where NamParType = “Person”
Summary String = NamFullName  +  “ : “  +  NamOrganization + “ - “ + NamDepartment

e.g. (irn 7124) = Ms Sharon D. Grant : Field Museum of Natural History - Technology

## [UPDATED]  Where NamParType = “Organization”
	Summary String = NamOrganization + “ - “ + NamDepartment

	e.g. (irn 199177) = University of Guelph - Biodiversity Institute of Ontario

# [NEW]  Where NamParType = “Cultural Group”
	Summary String = NamOrganization

	e.g., (irn 1827) = Mohegan Indian Tribe of Connecticut

# [NO CHANGE] Where NamParType = “Collaboration” 
		Summary String = ColCollaborationName

		e.g. (irn 199889) = RI-30 Team

