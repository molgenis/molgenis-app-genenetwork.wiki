Gene Network uses [leveldb](http://leveldb.org/) for storing numerical data such as gene function prediction Z-scores and tissue-specific expression. leveldb is a fast key-value store. The downside is that a leveldb database can only be used from one process at a time. When Gene Network is running, the databases are not accessible from other processes.

Each leveldb database is stored in a directory. config/local.js should contain the locations of the directories corresponding to the databases.

### Gene-to-prediction database

Entry keys in the gene-to-prediction database store the indices of annotated terms (indices are 16-bit big-endian unsigned integers) for a gene, or prediction Z-scores of a gene for each term in an external resource (such as Reactome or Human Phenotype Ontology). 16-bit big-endian unsigned integers are used to encode the Z-scores. This formula converts an encoded Z-score integer to an actual Z-score:
```
Z_actual = (Z_uint16be - 32768) / 1000
```
so effectively the Z-scores are stored with three decimal places and the supported range is from -32.768 to 32.767. Smaller or bigger values should be capped.

**Example of an entry:**

key: `!RNASEQ!ANNOTATIONS!ENSG00000000419!REACTOME`

value (stored as a buffer of unsigned 16-bit integers): `[i1, i2, ...]`
where i1 is the index of the first Reactome pathway annotated to the gene and i2 is the index of the second Reactome pathway annotated to the gene

key: `RNASEQ!PREDICTIONS!ENSG00000000419!REACTOME`

value (stored as a buffer of unsigned 16-bit integers): `[z0, z1, ..., zX]`
where z0 is the encoded prediction Z-score of the Reactome pathway with index 0 and X is the total number of Reactome pathways - 1

### Term-to-prediction database

There are two different kinds of entries in the term-to-prediction database. Type 1 entry keys start with an "!" and store information about pathways or phenotypes (which are referred to as *terms*) in an external resource (such as Reactome or Human Phenotype Ontology). Type 1 entry keys have JSON values and each value is an array of JavaScript objects describing the terms for a particular resource. Type 2 entry keys store the indices of annotated genes (indices are 16-bit big-endian unsigned integers) for a term, or prediction Z-scores of a term for each gene. 16-bit big-endian unsigned integers are used to encode the Z-scores. This formula converts an encoded Z-score integer to an actual Z-score:
```
Z_actual = (Z_uint16be - 32768) / 1000
```
so effectively the Z-scores are stored with three decimal places and the supported range is from -32.768 to 32.767. Smaller or bigger values should be capped.

**Example of a type 1 entry:**

key: `!RNASEQ!REACTOME`

value (stored as JSON):
``` JavaScript
[  
  {database: 'Reactome',
   id: 'REACTOME_DNA_REPLICATION',
   name: 'DNA Replication',
   url: 'http://www.reactome.org/content/query?q=DNA+Replication',
   numAnnotatedGenes: 102,
   auc: 0.9470392921602018,
   index_: 0},
  {database: 'Reactome',
   id: 'REACTOME_ACTIVATED_TLR4_SIGNALLING',
   name: 'Activated TLR4 signalling',
   url: 'http://www.reactome.org/content/query?q=Activated+TLR4+signalling',
   numAnnotatedGenes: 110,
   auc: 0.8839010746601627,
   index_: 1},
  ...
]
```

**Examples of a type 2 entry:**

key: `RNASEQ!ANNOTATIONS!REACTOME!REACTOME_DNA_REPLICATION`

value (stored as a buffer of unsigned 16-bit integers): `[i1, i2, ...]`
where i1 is the index of the first gene annotated to the pathway and i2 is the index of the second gene annotated to the pathway

key: `RNASEQ!PREDICTIONS!REACTOME!REACTOME_DNA_REPLICATION`

value (stored as a buffer of unsigned 16-bit integers): `[z0, z1, ..., zX]`
where z0 is the encoded prediction Z-score of the gene with index 0 and X is the total number of genes - 1

### Cell type database

In the examples here, there are two tissues (blood, kidney) stored in the database. Blood has two children (B-cells, T-cells).

There are two different kinds of entries in the cell type database. Type 1 entry keys start with an "!" and have JSON values, storing the names, number of samples, and children of tissues. The children, when present, can be different cell types (e.g. B-cells for blood) or "subtissues" (e.g. prefrontal cortex for brain). Type 2 entry keys store the data for each gene for each tissue and cell type: average expression, standard deviation, p-value and AUC.

**Example of a type 1 entry:**

key: `!RNASEQ!CELLTYPE`

value (stored as JSON): `[  
    {name: 'Blood', numSamples: 3214, children: [  
      {name: 'B-cells', numSamples: 321},  
      {name: 'T-cells', numSamples: 567}  
    ]},  
    {name: 'Kidney', numSamples: 567}]`

**Examples of a type 2 entry:**

key: `RNASEQ!ENSG00000000003!CELLTYPE!AVG`

value (stored as binary / raw byte array): `[a1, a2, a3, a4]`
where a1 is an average expression value for blood, a2 for B-cells, a3 for T-cells and a4 for kidney

key: `RNASEQ!ENSG00000000003!CELLTYPE!STDEV`

value (stored as binary / raw byte array): `[s1, s2, s3, s4]`
where s1 is a standard deviation for blood, s2 for B-cells, s3 for T-cells and s4 for kidney

key: `RNASEQ!ENSG00000000003!CELLTYPE!P`

value (stored as binary / raw byte array): `[p1, p2, p3, p4]`
where p1 is a p-value for blood, p2 for B-cells, p3 for T-cells and p4 for kidney

key: `RNASEQ!ENSG00000000003!CELLTYPE!AUC`
value (stored as binary / raw byte array): `[a1, a2, a3, a4]`
where a1 is an area under the curve (AUC) value for blood, a2 for B-cells, a3 for T-cells and a4 for kidney

The order of the type 2 values correspond to the order of the type 1 values.
