The BioPortal software generates a dictionary of terms from preferred labels and synonyms for all ontologies in the [BioPortal application](http://bioportal.bioontology.org/).  The software then creates a set of data files containing the number of times dictionary terms occur, both as singlets and in pairs, for each resource in the [NCBO Resource Index](http://www.bioontology.org/resources-index).  This page describes the content of these files.

For more information about how this data could be used in a research setting, refer to ["Building the graph of medicine from millions of clinical narratives"](http://www.nature.com/articles/sdata201432) by Samuel G. Finlayson, Paea LePendu, & Nigam H. Shah.

### Data Files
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

A sampling rate of 1 means that every document in the resource is visited during calculation of term singleton and co-frequency counts.  Sampling rates larger than 1 indicate that counts are calculated from a subset of the resource documents.  For example, a sampling rate of 100 means that the system only visits one document out of every 100.

#### Singleton frequency counts file
The singleton frequency counts data file indicates the total number of times dictionary terms occur in the documents for a particular resource.  In the example below, the term "above knee amputation" occurs once across the set of documents, "abscess" appears 6 times across the set of documents, etc.

     1  above knee amputation
     1  abrasion
     6  abscess
     4  absence
     3  absence of
     4  absent
     1  absolute
    11  absorb
     5  absorbing

File format: tab-delimited; column 1 = frequency count, column 2 = term.  Files are compressed using the gzip command.  To UNZIP a file, use the gunzip command: gunzip filename.tsv.gz

#### Co-frequency counts file
The co-frequency counts data file indicates the total number of pair-wise occurrences of dictionary terms in the documents for a particular resource.  In the example below, the terms "anaphylaxis" and "activity" occur 3 times across the set of documents, "anaphylaxis" and "allergic" appear 18 times across the set of documents, etc.

     1  anaphylaxis  activities
     3  anaphylaxis  activity
     1  anaphylaxis  actual
     3  anaphylaxis  additional
     1  anaphylaxis  affect
     8  anaphylaxis  after
    13  anaphylaxis  against
    18  anaphylaxis  allergic

Format: tab-delimited; column 1 = frequency count, columns 2 & 3 = terms.  Files are compressed using the gzip command.  To UNZIP a file, use the gunzip command: gunzip filename.tsv.gz

### Download links

Adverse Event Reporting System Data  
AgingGenesDB (via NIF)  
Antibody Registry (via NIF)  
ArrayExpress  
ARRS GoldMiner  
AutDB (via NIF)  
BioGRID (via NIF)  
BioModels  
Biositemaps  
caArray  
caNanoLab  
Cell Centered Database (via NIF)  
CellImageLibrary (via NIF)  
ClinicalTrials.gov  
Conserved Domain Database  
Coriell Cell Repository (via NIF)  
CTD ChemDisease (via NIF)  
CTD ChemGene (via NIF)  
CTD DiseasePathway (via NIF)  
Database of Genotypes and Phenotypes  
Drug Related Gene Database (via NIF)  
DrugBank  
Entrez Gene (via NIF)  
GEMMA (via NIF)  
Gene Expression Omnibus DataSets  
GeneNetwork (via NIF)  
Integrated Disease View (via NIF)  
Integrated Videos (via NIF)  
InterNano Process Database  
MICAD  
ModelDB (via NIF)  
NIH RePORTER (via NIF)  
Online Mendelian Inheritance in Man  
Pathway Commons  
PDSP Ki database (via NIF)  
PharmGKB [Disease]  
PharmGKB [Drug]  
PharmGKB [Gene]  
PubChem  
PubMed  
PubMedHealth Drugs (via NIF)  
PubMedHealth Tests (via NIF)  
Reactome  
ResearchCrossroads  
Stanford Microarray Database  
ToxinDB (via NIF)  
UniProt KB  
WikiPathways