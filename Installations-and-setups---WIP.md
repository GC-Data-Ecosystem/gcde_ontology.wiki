	1) Install from [protégé (stanford.edu)](https://protege.stanford.edu/)
	2) Extract and run protégé
		a. Plugins are not essential to get working but will be once logic is implemented
	3) Protégé setup: File > Preferences
		a. New Entities: 
			i. Start with > Specified IRI: https://github.com/GC-Data-Ecosystem/GCDE_ontology
			ii. End with > Auto-generated ID
			
		b. Auto-Generated ID:
			i. Select "Numeric (Iterative)"
			ii. Prefix: Enter "GCDE_"
			iii. Digit count: 7
			iv. Start: [usually start value is assigned by editor, so Editor_1 starts with 0001000, Editor_2: 0002000, etc)
			v. Select "Remember last ID between protégé sessions"
		
		c. User Details:
			i. Select "Use Git Username when available"
			ii. Enter [ORCID](https://orcid.org/) (Register to get ID from ORCID)
			
		d. New Entities metadata:
			i. Select "New Entities with Metadata"
			ii. Creator Value: Use ORCID (Press OK if ability to select isn't available and just added ORCID in User Details)
			
	4) Fork and clone the initial ontology repository from Github: [KrishnaUdaiwal/gcde_ontology (github.com)](https://github.com/KrishnaUdaiwal/gcde_ontology)
		a. Fork is the 2nd last option on the top-right of the page (Essentially creating a private copy of repo to work with to your own Github account; can also be deleted and re-forked any time so no issues)
		
		b. Clone repo locally using "Code" > Open with GitHub Desktop or Download ZIP
	5) Navigate to ./src/ontology/ 
		a. Edit gcde-idranges.owl to add your assigned ID range, or just ignore and fix ranges later
		b. Open gcde-edit.owl for working copy (The gcde in main folder is the release version which is part of pipeline release version)
			i. Opening for 1st time may ask for which id-ranges you want, where "Ontology-creator" can be selected to get working. Ranges can be manually fixed once starting to add communally. 
	6) Protégé entity CRUD:
		a. Select tab "Entities" > "Classes"
		
		b. Add all new entities under "Owl:Thing" (It is the everything from all entities get categorized), using "Add subclass" button circled in red. IRI will be automatically generated and name is used for the annotation "label" to define the entity.
		
		c. Add additional entities under created entity by selecting the entity, then selecting the "Add Subclass" button, or add distinct entity using the "Add Sibling Class" button beside it.