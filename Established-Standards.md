# esites
## Standard Country Names

All collections will use the ISO 3166 Country Names list (https://www.iso.org/iso-3166-country-codes.html; Search https://www.iso.org/obp/ui/#search) in the political hierarchy of all esites records country names. The official 2-letter code will be included in all Country records based on this value.

See “Documenting synonyms and historical names” for information on how to handle names not found in this list.

## Precise Localities
These are transliterations of the verbatim locality strings that have been cleaned and standardised:
- for use in georeferencing actions;
- as translations of non-English languages;
- as consolidations of duplicate site strings (e.g. Field notes vs label copy or botanical specimen duplicates.)

The following recommendations and agreed standards are also a good guide for creating locality strings for new collections.

### General recommendations:
#### Abbreviations 
Wherever possible, in order to remove ambiguity, abbreviations should be avoided and full terms used.

Exceptions: Agreed abbreviations
e.g. cardinal directions and distance units that can be used. Any user may propose a new abbreviation to be added to the list by submitting it to the EMu user group agenda for discussion for power users. 
https://docs.google.com/spreadsheets/d/1kpxAXh-_Y-54DmfuAOvTmFXckZsH2_VP1jFDLvCIUZw/

2. Fractions and decimals 
Be aware that conversion from a written fraction e.g. ¼ to a decimal e.g. 0.5 can have unintended consequences with regard to precision i.e. 0.5 is not the same as 0.500. Any such conversions for the purpose of georeferencing should be noted on the lat/lon tab in the georeferencing remarks field. Note that TRS fractions should not be converted to decimals.

3. Sentence Case and Capitalization 
Wherever possible use proper sentence structure and capitalization i.e. capitalize the first letter, end with a period.

4. Hierarchical site information
Be mindful of entering data from the most general to the most specific and use a consistent delimiter that is not a comma e.g. “Yellowstone Park; Pines Trail.” not “Pines Trail, Yellowstone Park”. This will assist greatly when data is parsed into its parent/child hierarchy.

5. Parentheses/braces/brackets
Square brackets “[]” are reserved for indicating a lack of legibility in the verbatim locality string. They should not be used in the precise locality
Text contained within “()” in a precise locality should be used to indicate an additional piece of information relevant to the locality. They should not be used for qualifiers which belong in the Collection Event or or alternatives see the Uncertainty Standard.

6. Repeated terms
Do NOT repeat the field name in the value unless it is a part of the official place name e.g. county or co. 

7. Verbatim label locality strings: 
When digitizing specimens the original locality string as documented on the specimen and should be entered as seen.  

8. Distance measurements
Where there is a measurement of distance in the locality string put the distance first e.g. “1 mi. West of Chicago” not  “Chicago, 1mi. west”. 

9. Geographic Ranks 
Should not be abbreviated. They should also not be entered into the state or county fields e.g. “Cook” not “Cook Co.”

10. Use of the word “The” in a country name
Unless it helps to disambiguate two country names then we will NOT include “The” in the name (at the beginning or end). So for example the country level record for “The Bahamas” will say “Bahamas”.

Specific discussions where the rule may be reversed are documented here: https://docs.google.com/spreadsheets/d/1vjh-QNcr93Jla8YVrfbooLqj5YY6xZF48-yp8cLhvkA  

See [#51](https://github.com/fieldmuseum/EMu-Documentation/issues/51) for discussion













