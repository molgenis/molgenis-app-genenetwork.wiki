Gene Network uses [leveldb](http://leveldb.org/) for storing numerical data such as gene function prediction Z-scores and tissue-specific expression. leveldb is a fast key-value store. The downside is that a leveldb database can only be accessed from one process at a time.

Each leveldb database is stored in a directory. config/local.js should contain the locations of the directories corresponding to the databases.

### Cell type database

In the examples here, there are two tissues (blood, kidney) stored in the database. Blood has two children (B-cells, T-cells).

There are two different kinds of entries in the cell type database. Type 1 entry keys start with an "!" and store the names, number of samples, and children of tissues. The children, when present, can be different cell types (e.g. B-cells for blood) or "subtissues" (e.g. prefrontal cortex for brain). Type 2 entry keys store the data for each gene for each tissue and cell type: average expression, standard deviation, p-value and AUC.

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
