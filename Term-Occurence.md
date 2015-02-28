The BioPortal software generates a dictionary of terms from preferred labels and synonyms for all ontologies in the [BioPortal application](http://bioportal.bioontology.org/).  The software then creates a set of data files containing the number of times dictionary terms occur, both as singlets and in pairs, for each resource in the [NCBO Resource Index](http://www.bioontology.org/resources-index).  This page describes the content of these files.

For more information about how this data could be used in a research setting, refer to ["Building the graph of medicine from millions of clinical narratives"](http://www.nature.com/articles/sdata201432) by Samuel G. Finlayson, Paea LePendu, & Nigam H. Shah.

### Data files
There are three data files associated with each resource in the Resource Index.

#### Sampling rate file
The sampling rate file is a simple text file that contains:
* resource acronym 
* total number of documents in the resource
* sampling rate used to create term singleton and co-frequency counts

The following is an example of the sampling rate file for the ArrayExpress resource:

     Acronym: AE
     Total documents: 48565  
     Sampling rate: 1

A sampling rate of 1 means that every document in the resource is visited during calculation of term singleton and co-frequency counts.  Sampling rates larger than 1 indicate that counts are calculated from a subset of documents.  For example, a sampling rate of 100 means that the system only visits one document out of every 100.

#### Singleton frequency counts file
The singleton frequency data file contains the total number of times dictionary terms occur in the documents for a particular resource.  In the example below, the term "above knee amputation" occurs once across the set of documents, "abscess" appears 6 times across the set of documents, etc.

     1  above knee amputation
     1  abrasion
     6  abscess
     4  absence
     3  absence of
     4  absent
     1  absolute
    11  absorb
     5  absorbing

File format: tab-delimited; column 1 = frequency count, column 2 = term.  Files are compressed using the gzip command.  To UNZIP a file, use the gunzip command: gunzip filename.tsv.gz.

#### Co-frequency counts file
The co-frequency data file contains the total number of pair-wise occurrences of dictionary terms in the documents for a particular resource.  In the example below, the pair of terms "anaphylaxis" and "activity" occur in 3 documents of the resource, the pair "anaphylaxis" and "allergic" occur in 18 documents, etc.

     1  anaphylaxis  activities
     3  anaphylaxis  activity
     1  anaphylaxis  actual
     3  anaphylaxis  additional
     1  anaphylaxis  affect
     8  anaphylaxis  after
    13  anaphylaxis  against
    18  anaphylaxis  allergic

Format: tab-delimited; column 1 = frequency count, columns 2 & 3 = terms.  Files are compressed using the gzip command.  To UNZIP a file, use the gunzip command: gunzip filename.tsv.gz.

### Resource Index data file directories

[Adverse Event Reporting System Data](http://www.bioontology.org/resource_index/cooccurrence/AERS/)  
[AgingGenesDB (via NIF)](http://www.bioontology.org/resource_index/cooccurrence/AGDB/)  
[Antibody Registry (via NIF)](http://www.bioontology.org/resource_index/cooccurrence/ABR/)  
[ArrayExpress](http://www.bioontology.org/resource_index/cooccurrence/AE/)  
[ARRS GoldMiner](http://www.bioontology.org/resource_index/cooccurrence/GM/)  
[AutDB (via NIF)](http://www.bioontology.org/resource_index/cooccurrence/AUTDB/)  
[BioGRID (via NIF)](http://www.bioontology.org/resource_index/cooccurrence/BGRD/)  
[BioModels](http://www.bioontology.org/resource_index/cooccurrence/BIOM/)  
[Biositemaps](http://www.bioontology.org/resource_index/cooccurrence/BSM/)  
[caArray](http://www.bioontology.org/resource_index/cooccurrence/CARY/)  
[caNanoLab](http://www.bioontology.org/resource_index/cooccurrence/CANANO/)  
[Cell Centered Database (via NIF)](http://www.bioontology.org/resource_index/cooccurrence/CCDB/)  
[CellImageLibrary (via NIF)](http://www.bioontology.org/resource_index/cooccurrence/CIL/)  
[ClinicalTrials.gov](http://www.bioontology.org/resource_index/cooccurrence/CT/)  
[Conserved Domain Database](http://www.bioontology.org/resource_index/cooccurrence/CDD/)  
[Coriell Cell Repository (via NIF)](http://www.bioontology.org/resource_index/cooccurrence/CCR/)  
[CTD ChemDisease (via NIF)](http://www.bioontology.org/resource_index/cooccurrence/CTDCD/)  
[CTD ChemGene (via NIF)](http://www.bioontology.org/resource_index/cooccurrence/CTDCG/)  
[CTD DiseasePathway (via NIF)](http://www.bioontology.org/resource_index/cooccurrence/CTDDP/)  
[Database of Genotypes and Phenotypes](http://www.bioontology.org/resource_index/cooccurrence/GAP/)  
[Drug Related Gene Database (via NIF)](http://www.bioontology.org/resource_index/cooccurrence/DRGDB/)  
[DrugBank](http://www.bioontology.org/resource_index/cooccurrence/DBK/)  
[Entrez Gene (via NIF)](http://www.bioontology.org/resource_index/cooccurrence/EG/)  
[GEMMA (via NIF)](http://www.bioontology.org/resource_index/cooccurrence/GEMMA/)  
[Gene Expression Omnibus DataSets](http://www.bioontology.org/resource_index/cooccurrence/GEO/)  
[GeneNetwork (via NIF)](http://www.bioontology.org/resource_index/cooccurrence/GENET/)  
[Integrated Disease View (via NIF)](http://www.bioontology.org/resource_index/cooccurrence/IDV/)  
[Integrated Videos (via NIF)](http://www.bioontology.org/resource_index/cooccurrence/NIV/)  
[InterNano Process Database](http://www.bioontology.org/resource_index/cooccurrence/INPD/)  
[MICAD](http://www.bioontology.org/resource_index/cooccurrence/MICAD/)  
[ModelDB (via NIF)](http://www.bioontology.org/resource_index/cooccurrence/MDB/)  
NIH RePORTER (via NIF)  
[Online Mendelian Inheritance in Man](http://www.bioontology.org/resource_index/cooccurrence/OMIM/)  
[Pathway Commons](http://www.bioontology.org/resource_index/cooccurrence/PC/)  
[PDSP Ki database (via NIF)](http://www.bioontology.org/resource_index/cooccurrence/PDSP/)  
[PharmGKB [Disease]](http://www.bioontology.org/resource_index/cooccurrence/PGDI/)  
[PharmGKB [Drug]](http://www.bioontology.org/resource_index/cooccurrence/PGDR/)  
[PharmGKB [Gene]](http://www.bioontology.org/resource_index/cooccurrence/PGGE/)  
[PubChem](http://www.bioontology.org/resource_index/cooccurrence/PCM/)  
[PubMed](http://www.bioontology.org/resource_index/cooccurrence/PM/)  
[PubMedHealth Drugs (via NIF)](http://www.bioontology.org/resource_index/cooccurrence/PMH/)  
[PubMedHealth Tests (via NIF)](http://www.bioontology.org/resource_index/cooccurrence/PMHT/)  
[Reactome](http://www.bioontology.org/resource_index/cooccurrence/REAC/)  
[ResearchCrossroads](http://www.bioontology.org/resource_index/cooccurrence/RXRD/)  
[Stanford Microarray Database](http://www.bioontology.org/resource_index/cooccurrence/SMD/)  
[ToxinDB (via NIF)](http://www.bioontology.org/resource_index/cooccurrence/TOXIN/)  
[UniProt KB](http://www.bioontology.org/resource_index/cooccurrence/UPKB/)  
[WikiPathways](http://www.bioontology.org/resource_index/cooccurrence/WP/)

### Converting terms to classes
In addition to the singleton and co-frequency counts of dictionary terms provided in the data files above, researchers may wish to calculate counts for occurrences of ontology classes.  To assist in this calculation, the BioPortal software generates a file that maps dictionary terms to their corresponding classes.

The mapping file contains an alphabetically sorted list of all terms (preferred labels and synonyms) in the BioPortal application.  Each row contains a term, the ontology in which the term appears, and the corresponding class ID for the term.

In the following example excerpt from the mapping file, the term CELL appears in the [BIRNLEX ontology](http://bioportal.bioontology.org/ontologies/BIRNLEX/?p=classes&conceptid=http%3A%2F%2Fbioontology.org%2Fprojects%2Fontologies%2Fbirnlex%23birnlex_12&jump_to_nav=true) with class ID *ht<span>tp://</span>bioontology.org/projects/ontologies/birnlex#birnlex_12*.  CELL also appears in the [RXNORM ontology](http://bioportal.bioontology.org/ontologies/RXNORM/?p=classes&conceptid=http%3A%2F%2Fpurl.bioontology.org%2Fontology%2FSTY%2FT025&jump_to_nav=true) with class ID *ht<span>tp://</span>purl.bioontology.org/ontology/STY/T025*, etc.

     CELL  BIRNLEX  http://bioontology.org/projects/ontologies/birnlex#birnlex_12
     CELL  RXNORM   http://purl.bioontology.org/ontology/STY/T025
     CELL  SAO      http://ccdb.ucsd.edu/SAO/1.2#sao1813327414
     CELL  SCTSPA   http://purl.bioontology.org/ontology/STY/T025
     CELL  SIO      http://semanticscience.org/resource/SIO_010001
     CELL  SNMI     http://purl.bioontology.org/ontology/STY/T025
     CELL  SNOMEDCT http://purl.bioontology.org/ontology/SNOMEDCT/362837007

Format: tab-delimited; column 1 = term, column 2 = ontology acronym, column 3 = class ID.  File is compressed using the gzip command.  To UNZIP, use the gunzip command: gunzip labels_to_classes.tsv.

[**Download mapping file**](http://www.bioontology.org/resource_index/cooccurrence/labels_to_classes.tsv.gz)