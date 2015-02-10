This page describes the content of term co-occurrence data files for the [NCBO Resource Index](http://www.bioontology.org/resources-index).  There are two data files for each resource in the Resource Index:

**Co-frequency counts file**

Format: tab-delimited; column 1 = frequency count, columns 2 & 3 = terms, e.g.:

     1  anaphylaxis  activities
     3  anaphylaxis  activity
     1  anaphylaxis  actual
     3  anaphylaxis  additional
     1  anaphylaxis  affect
     8  anaphylaxis  after
    13  anaphylaxis  against
    18  anaphylaxis  allergic

**Singleton frequency counts file**

Format: tab-delimited; column 1 = frequency count, column 2 = term, e.g.:

     1  above knee amputation
     1  abrasion
     6  abscess
     4  absence
     3  absence of
     4  absent
     1  absolute
    11  absorb
     5  absorbing

All files are compressed using the gzip command.  To UNZIP a file, use the gunzip command:

    %> gunzip filename.tsv.gz

**Download links**

Adverse Event Reporting System Data
* [co-frequency counts](http://www.bioontology.org/resource_index/cooccurrence/aers_1420762836_cofreqs_counts.tsv.gz)
* [singlets counts](http://www.bioontology.org/resource_index/cooccurrence/aers_1420762836_singlets_counts.tsv.gz)

Antibody Registry (via NIF)
* [co-frequency counts](http://www.bioontology.org/resource_index/cooccurrence/abr_1420765245_cofreqs_counts.tsv.gz)
* [singlets counts](http://www.bioontology.org/resource_index/cooccurrence/abr_1420765245_singlets_counts.tsv.gz)

For more information about medical term co-occurrence, please refer to the paper "Building the graph of medicine from millions of clinical narratives" by Samuel G. Finlayson, Paea LePendu, & Nigam H. Shah.  [Website](http://www.nature.com/articles/sdata201432), [PDF](http://www.nature.com/articles/sdata201432.pdf)
