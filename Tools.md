# Tools

<!---TODO: Casper, describe creation of ISA metadata-->
## Preparation of ISA metadata and conversion to rdf-turtle format
The experimental data, as described in [Su et al. 2020][Su2020] is captured in the Investigation/Study/Assay (ISA) metadata framework ([Sansone et al. 2012][Sansone2012]). A Jupyter Notebook that was used to create these ISA files can be found in [`tools/Su_2020_prepare_ISA_metadata`](https://github.com/Xomics/TWOCdemonstrator/tree/main/tools/Su_2020_prepare_ISA_metadata). More information on the ISA framework can be found on the [ISAtools website](https://isa-tools.org/). The ISA files generated in tubular format(.tsv) are then used to generate rdf triples. Since our sparql endpoint is the FairDataPoint, in which the triplestore is GraphDB, we converted the ISA-tab files into rdf-turtle format(.ttl). The script for this conversion is [`tools/Su_2020_prepare_ISA_metadata/isa-to-rdfs.py`](https://github.com/Xomics/TWOCdemonstrator/blob/main/tools/Su_2020_prepare_ISA_metadata/isa-to-rdfs.py). The transformation instruction is done by following the guide from the [cookbook](https://github.com/ISA-tools/isa-api/blob/master/isa-cookbook/content/notebooks/querying-isa-with-graphql-and-sparql.ipynb) provided by isatool author.

## Preparation of metabolomics data and metadata

Metabolomics data has been extracted from Supplementary Table S1 from [Su et al., 2020][Su2020]. Metabolite names were mapped to ChEBI identifiers and omics data and features metadata files in .csv format were created.

The R notebook used to execute the different preparation steps can be found in [`tools/Su_2020_prepare_metabolomics`](https://github.com/Xomics/TWOCdemonstrator/tree/main/tools/Su_2020_prepare_metabolomics). It contains descriptions of each preparation step. A rendered .html is [also available](https://github.com/Xomics/TWOCdemonstrator/blob/main/tools/Su_2020_prepare_metabolomics/convert_data_metadata_chebi.html). A detailed description of the generated output files is available in the [Metabolomics section of Data and metadata](https://github.com/Xomics/TWOCdemonstrator/wiki/Data-and-metadata#metabolomics). Additional information on setting up the R environment is available in the [README file](https://github.com/Xomics/TWOCdemonstrator/tree/main/tools/Su_2020_prepare_metabolomics).

## Preparation and FAIRification of phenotypic data

The FAIRification of the phenotypic data were obtained from Supplementary Table S1 from [Su et al., 2020][Su2020]. With the phenopackets schema (https://phenopacket-schema.readthedocs.io/en/latest/index.html), we could categorize the data entries accordingly. The data (in csv format) will then need to be converted into RDFs to import into Fair data point. This process is done by the Fair Data Cube infrastructure  (https://github.com/Xomics/FAIRDataCube/tree/FDCube-in-box), which was inspired by the cde-in-box(https://github.com/ejp-rd-vp/cde-in-box) method. This process requires the csv data formatting and yarrrml template generation. These two steps can be done by using the python scripts written in [`tools/Su_2020_prepare_phenotype_data`](https://github.com/Xomics/TWOCdemonstrator/tree/main/tools/Su_2020_prepare_phenotype_data).

<!---References listed below-->

[Sansone2012]: https://doi.org/10.1038/ng.1054 "Sansone et al. 2012. Toward interoperable bioscience data. Nat Genet 44: 121–126"
[Su2020]: https://doi.org/10.1016/j.cell.2020.10.037 "Su et al. 2020. Multi-Omics Resolves a Sharp Disease-State Shift between Mild and Moderate COVID-19, Cell 183 (6): 1479-1495.e20"