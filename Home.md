# [UNDER CONSTRUCTION]
# Metadata Element List

## Finding Aid Level
* [Finding Aid Identifier](#finding-aid-identifier)
* [Title of Finding Aid](title-of-finding-aid#)
* [Creator of Finding Aid](#creator-of-finding-aid)
* [Publisher of Finding Aid](#publisher-of-finding-aid)
* [Publication Date of Finding Aid](#publication-date-of-finding-aid)
* [Creation Date of Finding Aid](#creation-date-of-finding-aid)

## Collection Level
* [Acquisition Number](#acquisition-number)
* [Title of Collection](#title-of-collection)
* [Creator of Collection](#creator-of-collection)
* [Language of Collection](#language-of-collection)
* [Extent of Collection](#extent-of-collection)
* [Temporal Coverage of Collection](#temporal-coverage-of-collection)
* [Scope and Content of Collection](#scope-and-content-of-collection)
* [Biography or History](#biography-or-history)
* [Abstract](#abstract)
* [Collection Subject Headings](#collection-subject-headings)
* [Related Material](#related-material)
* [Repository](#repository)
* [Conditions Governing Use](#conditions-governing-use)
* [Preferred Citation](#preferred-citation)

<!--
## Series Level
* [Title of Series](#title-of-series)
* [Number of Series](#number-of-series)
* [Scope and Content of Series](#scope-and-content-of-series)
-->

## Item Level
* [Identifier](#identifier)
* [Title](#title)
* [Creator](#creator)
* [Contributor](#contributor)
* [Creation Date](#creation-date)
* [Sort Date](#sort-date)
* [Display Date](#display-date)
* [Language](#language)
* [Type of Resource](#type-of-resource)
* [Genre](#genre)
* [Subject](#subject)
* [Temporal Coverage](#temporal-coverage)
* [Geographic Coverage](#geographic-coverage)
* [Abstract](#abstract)
* [Collection Title](#collection-title)
* [Series](#series)
* [Container](#container)
* [Depositor](#depositor)
* [Owner](#owner)

&nbsp;

# Metadata Element Descriptions
**Note:** The elements appear in the order in which they would appear in the record.


## Finding Aid Level

### FINDING AID IDENTIFIER
|CSV Element|finding_aid_identifier|
|---|---|
|Description|A unique identifier that serves as an unambiguous reference to the finding aid.|
|Required|Yes|
|Repeatable|No|
|EAD Element|ead:eadheader/ead:eadid|
|Dublin Core Mapping|dc.identifier|
|Vocabulary/Encoding Scheme(s)|Must be a unique string in the digital repository system.|
|Notes|Alpha-numeric or numeric string, with or without special characters like periods (.) or dashes (-).|
|Example(s)|US-PPiU-ais200711|

[Jump to Finding Aid Level](#finding-aid-level)

### TITLE OF FINDING AID
|CSV Element|finding_aid_title|
|---|---|
|Description|The official name given to the finding aid.|
|Required|Yes|
|Repeatable|No|
|EAD Element|ead:eadheader/ead:filedesc/ead:titlestmt/ead:titleproper/ead:author|
|Dublin Core Mapping|dc.identifier|
|Vocabulary/Encoding Scheme(s)|Free text. No limitations.|
|Notes||
|Example(s)|Guide to the American Left Ephemera Collection, 1875-2015|

[Jump to Finding Aid Level](#finding-aid-level)

### CREATOR OF FINDING AID
|CSV Element|finding_aid_creator|
|---|---|
|Description|An entity primarily responsible for making the content of the finding aid.|
|Required|Yes|
|Repeatable|Yes|
|EAD Element|ead:eadheader/ead:filedesc/ead:titlestmt/ead:titleproper/ead:author|
|Dublin Core Mapping|dc.creator|
|Vocabulary/Encoding Scheme(s)|[Library of Congress Name Authority File (LCNAF)](https://id.loc.gov/authorities/names.html), if possible|
|Notes|If LCNAF term does not exist, uses a similar syntax (Last Name, First Name, YYYY-YYYY).|
|Example(s)|Finding aid prepared by Lindsay Bedford and Patrick Trembeth with assistance provided by Dr. Richard Oestreicher.|

[Jump to Finding Aid Level](#finding-aid-level)

### PUBLISHER OF FINDING AID
|CSV Element|finding_aid_publisher|
|---|---|
|Description|The institution or agency responsible for distribution of the finding aid.|
|Required|Yes|
|Repeatable|No|
|EAD Element|ead:eadheader/ead:filedesc/ead:publicationstmt/ead:publisher|
|Dublin Core Mapping|dc.publisher|
|Vocabulary/Encoding Scheme(s)|Free text. No limitations.|
|Notes||
|Example(s)|ULS Archives &amp; Special Collections|

[Jump to Finding Aid Level](#finding-aid-level)

### PUBLICATION DATE OF FINDING AID
|CSV Element|finding_aid_publication_date|
|---|---|
|Description|A date |
|Required|Yes|
|Repeatable|No|
|EAD Element|ead:eadheader/ead:filedesc/ead:publicationstmt/ead:date|
|Dublin Core Mapping|dc.date|
|Vocabulary/Encoding Scheme(s)|Free text. No limitations.|
|Notes|[Notes Here]|
|Example(s)|July 2012|

[Jump to Finding Aid Level](#finding-aid-level)

### CREATION DATE OF FINDING AID
|CSV Element|finding_aid_creation_date|
|---|---|
|Description|[Description Here]|
|Required|Yes|
|Repeatable|No|
|EAD Element|ead:profiledesc/ead:creation/ead:date|
|Dublin Core Mapping|dc.date|
|Vocabulary/Encoding Scheme(s)|[ISO 8601](https://www.iso.org/iso-8601-date-and-time-format.html)|
|Notes|Complete date plus hours, minutes, and time zone: YYYY-MM-DDThh:mm-TZD|
|Example(s)|2017-08-29T07:46-0400|

[Jump to Finding Aid Level](#finding-aid-level)

&nbsp;
## Collection Level

### ACQUISITION NUMBER
|CSV Element|acquisition_number|
|---|---|
|Description| A name given to the resource.|
|Required|Yes|
|Repeatable|No|
|EAD Element|ead:archdesc[@level="collection"]/ead:did/ead:unitid|
|Dublin Core Mapping|dc.identifier|
|Vocabulary/Encoding Scheme(s)|Free text. No limitations.|
|Notes|Alpha-numeric or numeric string, with or without special characters like periods (.)|
|Example(s)|AIS.2007.11|

[Jump to Collection Level](#collection-level)

### TITLE OF COLLECTION
|CSV Element|collection_title|
|---|---|
|Description| A name given to the resource.|
|Required|Yes|
|Repeatable|No|
|EAD Element|ead:archdesc[@level="collection"]/ead:did/ead:unittitle|
|Dublin Core Mapping|dc.title|
|Vocabulary/Encoding Scheme(s)|Free text. No limitations.|
|Notes||
|Example(s)|American Left Ephemera Collection|

[Jump to Collection Level](#collection-level)

### CREATOR OF COLLECTION
|CSV Element|collection_creator|
|---|---|
|Description|[Description Here]|
|Required|Yes|
|Repeatable|No|
|EAD Element|ead:|
|Dublin Core Mapping|dc.creator|
|Vocabulary/Encoding Scheme(s)|<ul><li>[Library of Congress Name Authority File (LCNAF)](https://id.loc.gov/authorities/names.html), if possible.</li><li>Free text. No limitations.</li>|
|Notes|If LCNAF term does not exist, use a similar syntax (Last Name, First Name, YYYY-YYYY).|
|Example(s)|Oestreicher, Richard Jules, 1947-|

[Jump to Collection Level](#collection-level)

### LANGUAGE OF COLLECTION
|CSV Element|collection_language|
|---|---|
|Description|[Description Here]|
|Required|Yes|
|Repeatable|Yes|
|EAD Element|ead:archdesc[@level="collection"]/ead:did/ead:langmaterial/language[@langcode]|
|Dublin Core Mapping|dc.language|
|Vocabulary/Encoding Scheme(s)|[ISO 639-2b](https://www.loc.gov/standards/iso639-2/php/code_list.php)|
|Notes||
|Example(s)|eng|

[Jump to Collection Level](#collection-level)

### EXTENT OF COLLECTION
|CSV Element|collection_extent|
|---|---|
|Description|[Description Here]|
|Required|Yes|
|Repeatable|Yes|
|EAD Element|ead:archdesc[@level="collection"]/ead:did/ead:physdesc/ead:extent|
|Dublin Core Mapping|dc.extent|
|Vocabulary/Encoding Scheme(s)|Free text. No limitations.|
|Notes||
|Example(s)|<ul><li>22.75 linear feet</li><li>(37 boxes)</li></ul>|

[Jump to Collection Level](#collection-level)

### TEMPORAL COVERAGE OF COLLECTION
|CSV Element|collection_temporal_coverage|
|---|---|
|Description|[Description Here]|
|Required|Yes|
|Repeatable|Yes|
|EAD Element|ead:archdesc[@level="collection"]/ead:did/ead:unitdate|
|Dublin Core Mapping|dc.coverage|
|Vocabulary/Encoding Scheme(s)|Free text. No limitations.|
|Notes||
|Example(s)|1875-2015</li>|

[Jump to Collection Level](#collection-level)

### SCOPE AND CONTENT OF COLLECTION
|CSV Element|collection_scope_and_content|
|---|---|
|Description|[Description Here]|
|Required|No|
|Repeatable|Yes|
|EAD Element|ead:archdesc[@level="collection"]/ead:scopecontent/p|
|Dublin Core Mapping|dc.description|
|Vocabulary/Encoding Scheme(s)|Free text. No limitations.|
|Notes||
|Example(s)|The collection includes items from the 1870s to the present including periodicals, photographs, letters, pamphlets, books, posters, flyers, labels, pins and other objects, but it emphasizes ephemeral items (e.g., items made for one time or brief usage and then likely to be discarded). While the majority of these items were produced by the Socialist Party USA (SPUSA), Communist Party USA (CPUSA), Students for a Democratic Society (SDS), or organizations linked to them, the collection also includes material from a wide variety of other organizations and movements as well as from unaffiliated activists and radical intellectuals. <br><br>Dr. Richard Oestreicher wrote all of the scope and content notes within the collection as well as writing the History section.|

[Jump to Collection Level](#collection-level)

### BIOGRAPHY OR HISTORY
|CSV Element|biography_or_history|
|---|---|
|Description|[Description Here]|
|Required|No|
|Repeatable|Yes|
|EAD Element|ead:archdesc[@level="collection"]/ead:bioghist/p|
|Dublin Core Mapping|dc.description|
|Vocabulary/Encoding Scheme(s)|Free text. No limitations.|
|Notes||
|Example(s)|Left and Right as political designations date to the French Revolution when the Jacobins sat on the left in the National Assembly and the Girondins on the right. The Left has come to mean movements, organizations, and intellectual or cultural tendencies that emphasize an egalitarian ethos, a utopian vision of social reconstruction, and a commitment to agitation and action to advance that ethos and vision.|

[Jump to Collection Level](#collection-level)

### COLLECTION SUBJECT HEADINGS
|CSV Element|subject_headings|
|---|---|
|Description|[Description Here]|
|Required|No|
|Repeatable|Yes|
|EAD Element|ead:archdesc[@level="collection"]/ead:controlaccess|
|Dublin Core Mapping|dc.subject|
|Vocabulary/Encoding Scheme(s)|<ul><li>[Library of Congress Name Authority File (LCNAF)](http://id.loc.gov/authorities/names.html)</li><li>[Art & Architecture Thesaurus (AAT)](https://www.getty.edu/research/tools/vocabularies/aat/)</li><li>[Faceted Application of Subject Terminology (FAST)](https://www.oclc.org/research/themes/data-science/fast/download.html)</li><li>[Children's Subject Headings (CSH)](https://www.loc.gov/aba/cyac/childsubjhead.html)</li><li>[Library of Congress Subject Headings Supplemental Vocabularies: Children’s Headings (LCSHAC)](http://id.loc.gov/authorities/childrensSubjects.html)</li><li>[Medical Subject Headings (MeSH)](https://www.nlm.nih.gov/mesh/meshhome.html)</li><li>[National Agricultural Library](https://agclass.nal.usda.gov/)</li><li>[Répertoire de vedettes-matière (RVM)](https://rvmweb.bibl.ulaval.ca/eccueil)</li><li>[ISO 8601 — Date and Time Format](https://www.iso.org/iso-8601-date-and-time-format.html)</li><li>[MARC Code List for Geographic Areas](https://www.loc.gov/marc/geoareas/)</li><li>[MARC Code List for Countries](https://www.loc.gov/marc/countries/countries_code.html)</li><li>[ISO 3166 — Country Codes](https://www.iso.org/iso-3166-country-codes.html)</li></ul>|
|Notes||
|Example(s)|<ul><li>Communist Party of the United States of America. -- History -- Sources</li><li>Buttons (Information artifacts)</li><li>Christian socialism -- United States -- History -- Sources</li><li>Pamphlets</li><li>Politics</li><li>Vietnam War, 1961-1975</li></ul>|

[Jump to Collection Level](#collection-level)

### RELATED MATERIAL
|CSV Element|related_material|
|---|---|
|Description|[Description Here]|
|Required|No|
|Repeatable|Yes|
|EAD Element|ead:archdesc[@level="collection"]/ead:relatedmaterial|
|Dublin Core Mapping|dc.relation|
|Vocabulary/Encoding Scheme(s)|Free text. No limitations.|
|Notes|Preferred Citation for related collection, including collection title, date range for collection, Acquition Number, Repository, and Depositor. |
|Example(s)|A.E. Forbes Communist Collection, 1921-1972, AIS.2000.07, Archives &amp; Special Collections, University of Pittsburgh Library System|

[Jump to Collection Level](#collection-level)

### REPOSITORY
|CSV Element|repository|
|---|---|
|Description|[Description Here]|
|Required|Yes|
|Repeatable|No|
|EAD Element|ead:archdesc[@level="collection"]/ead:did/ead:repository|
|Dublin Core Mapping||
|Vocabulary/Encoding Scheme(s)|Free text. No limitations.|
|Notes||
|Example(s)|ULS Archives &amp; Special Collections</li>|

[Jump to Collection Level](#collection-level)

### CONDITIONS GOVERNING USE
|CSV Element|conditions_governing_use|
|---|---|
|Description|[Description Here]|
|Required|Yes|
|Repeatable|No|
|EAD Element|ead:archdesc[@level="collection"]/ead:userestrict/p|
|Dublin Core Mapping|dc.rights|
|Vocabulary/Encoding Scheme(s)|Free text. No limitations.|
|Notes||
|Example(s)|The University of Pittsburgh holds the property rights to the material in this collection, but the copyright may still be held by the original creator/author. Researchers are therefore advised to follow the regulations set forth in the U.S. Copyright Code when publishing, quoting, or reproducing material from this collection without the consent of the creator/author or that go beyond what is allowed by fair use.|

[Jump to Collection Level](#collection-level)

### PREFERRED CITATION
|CSV Element|preferred_citation|
|---|---|
|Description|[Description Here]|
|Required|Yes|
|Repeatable|No|
|EAD Element|ead:archdesc[@level="collection"]/ead:prefercite/p|
|Dublin Core Mapping||
|Vocabulary/Encoding Scheme(s)|Free text. No limitations.|
|Notes|Typically includes Title of Collection, Temporal Coverage, Repository, and Depositor.|
|Example(s)|American Left Ephemera Collection, 1875-2015, AIS.2007.11, Archives &amp; Special Collections, University of Pittsburgh Library System|

[Jump to Collection Level](#collection-level)

&nbsp;
## Item Level

### IDENTIFIER
|CSV Element|identifier|
|---|---|
|Description|[Description Here]|
|Required|Yes|
|Repeatable|No|
|MODS Element(s)|mods:identifier[@type="pitt"]|
|Dublin Core Mapping|dc.identifier|
|Vocabulary/Encoding Scheme(s)|Must be a unique string in the digital repository system.|
|Notes|Alpha-numeric or numeric string, with or without special characters like periods (.) or dashes (-)|
|Example(s)|<ul><li>List Item</li></ul>|

[Jump to Item Level](#item-level)

### CREATOR
|CSV Element|creator|
|---|---|
|Description|[Description Here]|
|Required|No|
|Repeatable|Yes|
|MODS Element(s)|mods:name/mods:namePart with mods:role/mods:roleTerm="creator"|
|Dublin Core Mapping|dc.creator|
|Vocabulary/Encoding Scheme(s)|<ul><li>[Library of Congress Name Authority File (LCNAF)](https://id.loc.gov/authorities/names.html), if possible</li><li>[MARC Relators](http://id.loc.gov/vocabulary/relators.htm)</li></ul>|
|Notes|If LCNAF term does not exist, use a similar syntax (Last Name, First Name, YYYY-YYYY).|
|Example(s)|Stockton, Frank R., 1834-1902|

[Jump to Item Level](#item-level)

### CONTRIBUTOR
|CSV Element|contributor|
|---|---|
|Description|Contributor is the person or corporate entity that contributed in the creation and distribution of the resource.|
|Required|No|
|Repeatable|Yes|
|MODS Element(s)|mods:|
|Dublin Core Mapping|dc.contributor|
|Vocabulary/Encoding Scheme(s)|<ul><li>[Library of Congress Name Authority File (LCNAF)](https://id.loc.gov/authorities/names.html), if possible</li><li>[MARC Relators](http://id.loc.gov/vocabulary/relators.htm)</li></ul>|
|Notes||
|Example(s)|Abbot Renaud de Semur|

[Jump to Item Level](#item-level)

### CREATION DATE
|CSV Element|creation_date|
|---|---|
|Description|[Description Here]|
|Required|No|
|Repeatable|No|
|MODS Element(s)|mods:originInfo/mods:dateCreated|
|Dublin Core Mapping|dc.date|
|Vocabulary/Encoding Scheme(s)|[MARC 21 Format for Bibliographic Data  — 260 - Publication, Distribution, etc.](https://www.loc.gov/marc/bibliographic/bd260.html)|
|Notes||
|Example(s)|<ul><li>1872</li><li>1972-2010</li><li>1940/1950</li>184u/uuuu<li>1962-01-29</li></ul>|

[Jump to Item Level](#item-level)

### SORT DATE
|CSV Element|sort_date|
|---|---|
|Description|[Description Here]|
|Required|No|
|Repeatable|No|
|MODS Element(s)|mods:originInfo/mods:dateOther[@type="sort"]|
|Dublin Core Mapping|dc.date|
|Vocabulary/Encoding Scheme(s)|[ISO 8601](https://www.iso.org/iso-8601-date-and-time-format.html)|
|Notes|Complete date plus hours and minutes: YYYY-MM-DDThh:mm:ss|
|Example(s)|1872-01-01T00:00:00|

[Jump to Item Level](#item-level)

### DISPLAY DATE
|CSV Element|display_date|
|---|---|
|Description|[Description Here]|
|Required|No|
|Repeatable|No|
|MODS Element(s)|mods:originInfo/mods:dateOther[@type="display"]|
|Dublin Core Mapping|dc.date|
|Vocabulary/Encoding Scheme(s)|Free text. No limitations.|
|Notes||
|Example(s)|<ul><li>November 23, 2004</li><li>1977</li><li>ca. 1950-1960</li><li>Undated</li><li>Post-marked October 31, 1888</li><li>Likely during 80's</li><li>[189?]</li><li>February 9</li></li></ul>|

[Jump to Item Level](#item-level)

### LANGUAGE
|CSV Element|language|
|---|---|
|Description|[Description Here]|
|Required|Yes|
|Repeatable|Yes|
|MODS Element(s)|mods:language/mods:languageTerm|
|Dublin Core Mapping|dc.language|
|Vocabulary/Encoding Scheme(s)|[MARC Code List for Language](http://www.loc.gov/marc/languages/)|
|Notes||
|Example(s)|eng|

[Jump to Item Level](#item-level)

### TYPE OF RESOURCE
|CSV Element|type_of_resource|
|---|---|
|Description|[Description Here]|
|Required|Yes|
|Repeatable|No|
|MODS Element(s)|mods:typeOfResource|
|Dublin Core Mapping|dc.type|
|Vocabulary/Encoding Scheme(s)|[MARC 21 Format for Bibliographic Data — Leader](http://www.loc.gov/marc/bibliographic/bdleader.html) <br><br>**Restricted scheme data values for typeOfResource element**: text, cartographic, notated music, sound recording, sound recording - nonmusical, sound recording - musical, still image, moving image, kit three dimensional object, software, multimedia, mixed material|
|Notes||
|Example(s)|text|

[Jump to Item Level](#item-level)

### GENRE
|CSV Element|genre|
|---|---|
|Description|[Description Here]|
|Required|No|
|Repeatable|Yes|
|MODS Element(s)|<ul><li>mods:genre</li><li>mods:subject/mods:genre</li></ul>|
|Dublin Core Mapping|dc.type|
|Vocabulary/Encoding Scheme(s)|<ul><li>[MARC Genre Term List](https://www.loc.gov/standards/valuelist/marcgt.html)</li><li>[Art & Architecture Thesaurus (AAT)](https://www.getty.edu/research/tools/vocabularies/aat/)</li><li>[Faceted Application of Subject Terminology (FAST)](https://www.oclc.org/research/themes/data-science/fast/download.html)</li><li>[MARC Form of Musical Composition Code List](https://www.loc.gov/standards/valuelist/marcmuscomp.html)</li><li>[Library of Congress Genre/Form Terms](https://www.loc.gov/rr/print/tgm2/)</li><li>[RBMS Controlled Vocabularies: Genre Terms](https://rbms.info/vocabularies/genre/alphabetical_list.htm)</li><li>[Thesaurus for graphic materialsTGM II, Genre and physical characteristic terms](https://www.loc.gov/rr/print/tgm2/)</li><li>[RBMS Controlled Vocabularies: Provenance Evidence Terms](https://rbms.info/vocabularies/provenance/alphabetical_list.htm)</li><li>[Guidelines on Subject Access to Individual Works of Fiction, Drama, Etc., 2nd edition](http://experimental.worldcat.org/gsafd/)</li><li>[Term and Code List for RDA Content Types](https://www.loc.gov/standards/valuelist/rdacontent.html)</li><li>[Form terms for archival and manuscripts control](http://id.loc.gov/vocabulary/genreFormSchemes/ftamc.html)</li></ul>|
|Notes||
|Example(s)|<ul><li>text</li><li>novel</li><li>Embossed cloth binding (Binding)-1851</li><li>Fiction.</li><li>archival document</li></ul>|

[Jump to Item Level](#item-level)

### SUBJECT
|CSV Element|subject|
|---|---|
|Description|[Description Here]|
|Required|No
|Repeatable|Yes|
|MODS Element(s)|<ul><li>mods:subject/mods:topic</li><li>mods:subject/mods:name</li>titleInfo<li>mods:subject/mods:occupation</li><li>mods:subject/mods:</li></ul>|
|Dublin Core Mapping|dc.subject|
|Vocabulary/Encoding Scheme(s)|<ul><li>[Library of Congress Name Authority File (LCNAF)](http://id.loc.gov/authorities/names.html)</li><li>[Faceted Application of Subject Terminology (FAST)](https://www.oclc.org/research/themes/data-science/fast/download.html)</li><li>[Children's Subject Headings (CSH)](https://www.loc.gov/aba/cyac/childsubjhead.html)</li><li>[Library of Congress Subject Headings Supplemental Vocabularies: Children’s Headings (LCSHAC)](http://id.loc.gov/authorities/childrensSubjects.html)</li><li>[Medical Subject Headings (MeSH)](https://www.nlm.nih.gov/mesh/meshhome.html)</li><li>[National Agricultural Library](https://agclass.nal.usda.gov/)</li><li>[Répertoire de vedettes-matière (RVM)](https://rvmweb.bibl.ulaval.ca/eccueil)</li></ul>|
|Notes||
|Example(s)|<ul><li>Advertising</li><li>Pittsburgh</li></ul>|

[Jump to Item Level](#item-level)

### TEMPORAL COVERAGE
|CSV Element|temporal_coverage|
|---|---|
|Description|[Description Here]|
|Required|No|
|Repeatable|Yes|
|MODS Element(s)|mods:subject/mods:temporal|
|Dublin Core Mapping|dc.coverage|
|Vocabulary/Encoding Scheme(s)|Free text. No limitations.|
|Notes||
|Example(s)|<ul><li>List Item</li></ul>|

[Jump to Item Level](#item-level)

### GEOGRAPHIC COVERAGE
|CSV Element|geographic_coverage|
|---|---|
|Description|[Description Here]|
|Required|No|
|Repeatable|Yes|
|MODS Element(s)|<ul><li>mods:subject/mods:geographic</li><li>mods:subject/mods:geographicCode</li><li>mods:subject/mods:hierarchicalGeographic</li><li>mods:subject/mods:cartographics</li><li>mods:subject/mods:geographicCoordinates</li></ul>|
|Dublin Core Mapping|dc.coverage|
|Vocabulary/Encoding Scheme(s)|<ul><li>[MARC Code List for Geographic Areas](https://www.loc.gov/marc/geoareas/)</li><li>[MARC Code List for Countries](https://www.loc.gov/marc/countries/countries_code.html)</li><li>[MARC Code List for Countries](https://www.loc.gov/marc/countries/countries_code.html)</li><li>Free text. No limitations.</li></ul>|
|Notes||
|Example(s)|<ul><li>Downtown</li><li>n------<</li><li>North America</li></ul>|

[Jump to Item Level](#item-level)

### ABSTRACT
|CSV Element|abstract|
|---|---|
|Description|[Description Here]|
|Required|No|
|Repeatable|Yes|
|MODS Element(s)|mods:abstract|
|Dublin Core Mapping|dc.description|
|Vocabulary/Encoding Scheme(s)|Free text. No limitations.|
|Notes||
|Example(s)|<ul><li>Tom and Mary delight in their baby brother Charlie, while Tom befriends a boy from Georgia.</li><li>92 verso</li></ul>|

[Jump to Item Level](#item-level)

### COLLECTION TITLE
|CSV Element|collection_title|
|---|---|
|Description|[Description Here]|
|Required|No|
|Repeatable|No|
|MODS Element(s)|mods:relatedItem/mods:titleInfo/mods:title|
|Dublin Core Mapping|dc.relation|
|Vocabulary/Encoding Scheme(s)|Free text. No limitations.|
|Notes||
|Example(s)|Arlen Specter Senatorial Papers, Group 6. Public Relations and Media Files|

[Jump to Item Level](#item-level)

### SERIES
|CSV Element|series|
|---|---|
|Description|[Description Here]|
|Required|No|
|Repeatable|No|
|MODS Element(s)|<ul><li>mods:note[@type="series"]</li><li>mods:note[@type="subseries"]</li></ul>|
|Dublin Core Mapping|dc.relation|
|Vocabulary/Encoding Scheme(s)|Free text. No limitations.|
|Notes|Multiple values are separated by a semicolon (;), from broadest to narrowest series level.|
|Example(s)|IV. Press Office, 1981-2005; 1. Press Releases 1981-2005|

[Jump to Item Level](#item-level)

### CONTAINER
|CSV Element|container|
|---|---|
|Description|[Description Here]|
|Required|No|
|Repeatable|No|
|MODS Element(s)|mods:relatedItem[@type="host"]/mods:note[@type="container"]|
|Dublin Core Mapping||
|Vocabulary/Encoding Scheme(s)|Free text. No limitations.|
|Notes|Value may include one or more of the following: box, folder, shelf, drawer, reel, etc.|
|Example(s)|<ul><li>Box 14, Folder 32</li><li>Microfilm-cabinet Drawer 2 3, Reel 1</li><li>Reel 8</li></ul>|

[Jump to Item Level](#item-level)

### Owner
|CSV Element|owner|
|---|---|
|Description|[Description Here]|
|Required|No|
|Repeatable|No|
|MODS Element(s)|mods:relatedItem[@type="host"]/mods:note[@type="ownership"]|
|Dublin Core Mapping||
|Vocabulary/Encoding Scheme(s)|Free text. No limitations.|
|Notes||
|Example(s)|ULS Archives &amp; Special Collections|

[Jump to Item Level](#item-level)

### DEPOSITOR
|CSV Element|depositor|
|---|---|
|Description|[Description Here]|
|Required|No|
|Repeatable|No|
|MODS Element(s)|mods:name/mods:namePart with mods:role/mods:roleTerm="depositor"|
|Dublin Core Mapping||
|Vocabulary/Encoding Scheme(s)|Free text. No limitations.|
|Notes||
|Example(s)|<ul><li>University of Pittsburgh</li><li>African American Chamber of Commerce of Western Pennsylvania</li><li>Rodef Shalom Congregation</li></ul>|

[Jump to Item Level](#item-level)