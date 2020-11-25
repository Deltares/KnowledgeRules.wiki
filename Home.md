Welcome to the KnowledgeRules wiki!

# Vision
The vision for the KnowledgeRules GitHub is to be a storage platform for enviromental impact knowledge rules that are accessible to a wider community. This platform serves all types of environmental scientists and advisors, and thereby be accessible for both non-computer technical users as for technical use in models and scripting. Experts can contribute to improving and adding knowledge rules that relate the presence, behavior or functioning of abiotic parameters, life forms, landscapes and policy criteria in relation to the abiotic environment in a GitHub, a version controlled environment. By sharing this knowledge with each other and making it centrally available, will improve the application of available ecological knowledge. The platform will improve consistency and transparency of projects where environmental impact is investigated – man made or natural – is explored. The platform enables the community to perform essential quality assessment and show knowledge gaps. The platform thereby supports the assessment of models, field measurements and/or expert knowledge.

# Need
There are already many trait databases and knowledge rule collections out there (see overview). However, these traits do often not directly provide a suitable collection of data to determine the environmental boundaries of said species or trait. This withholds scientists, consultants and policy makers to use these data in decision making, for example by analyzing the impact of future environmental predictions. This project is setup to allow for easy access to this data, visually but also through data handling. Through this platform our system understanding on the reaction of a species, trait group or habitat type can be shared and used to determine impacts through expert analysis, measurement-based analysis or in modelling studies. By allowing for multiple collections of knowledge rules a system understanding can be made spatial, temporal and expert specific. By sharing this information, the platform assures that new studies can continue based on the latest system understandings.      

# Setup
This Open Access and Open Source storage platform to supply autecological knowledge rules in a consistent format.

## Structure
The following structure is currently present on GitHub. This provides the knowledgerule files, scripting librries, tool adapters for use in external tools and a validation scheme for the xml files.

* **- KnowledgeRules/**
* **--_knowledgerules/**
* ---Habitats/
* ---species/
* ---parameters/
* ---WFD_indicators
* ----ecological_status
* **--scripting/**
* ---update_knowledgerules/
* ---validat_xmls/
* ---view_xmls_tool/
* **--tool_adapters/**
* ---Deltares_Habitat/
* **--XMLSchema/**


## File format for storing knowledge rules
The XML format was choicen to store the knowledge rules. Most of the knowledge rules are too complex to store in a two dimensional manner. Sometimes these knowledge rules consist of limits, but can also contain response curves or formulas. In addition, preferable the metadata is directly linked to these knowledge rules. To facilitate this, a multidimensional format is needed, which is therefore more complex than for example CSV or a simple text file. A database would fulfill this need, but comes with the complexity that rules are stored in separate tables and the user requires knowledge on how to operate a database to retrieve the data. 
XML is a multidimensional storage format that remains readable with the human eye (non-binary). Based on XML schema’s the entries in an XML file can be restricted and guided. Thereby it allows for a consistent, but flexible format. To general ecologists this format might in the beginning be novel and complex to grasp.  Editing programs like Altova XML Spy allow for a clear overview of XML files, but are commercial products.
To make these rather technical formats understandable to a non- computer technical audience an interactive web interface and local viewing program were developed to showcase the information contained.

## Metadata
To have retrievable and reusable results it is key that the data provided contains information on the following subjects:
- 	What does the knowledge rule describe?
-	Who created these knowledge rules?
-	When were these knowledge rules created?
-	Which data was used to derive these knowledge rules?
-	Which techniques were used to derive these knowledge rules?
-	For which techniques can these knowledge rules be used?
-	What are the limitations of these knowledge rules (eg., time, space, system)?

And potentially:
-	What is the accuracy of these knowledge rules (eg., limitations system, limitations techniques, validation)?

## Scripting
Libraries to read knowledge rule files have currently been made available in the scripting language Python 3. We are also aiming to develop a connection to the scripting language R.

## Visualisation
Visualisation of the knowledge rule files is arranged through a local simple visualisation tool based on Python 3.
Our aim is to aswell build a web-based visualisation, potentially through a R Shiny application.

 