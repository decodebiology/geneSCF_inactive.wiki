Welcome to the geneSCF wiki!

Gene Set Clustering based on Functional annotation
----------------------------------------------------

This tool serves as command line tool for clustering the list of genes given by the users based on functional annotation (<a href="http://geneontology.org/">Geneontology</a>, <a href="http://www.genome.jp/kegg/">KEGG</a>, <a href="http://www.biocarta.com/">BIOCARTA</a> and <a href="http://www.reactome.org/">REACTOME</a>). It require gene list in the form of Entrez Gene ID or Official gene symbols (RefSeq) as a input.

<h4>Gene Ontology</h4><br>

Gene ontology is an database with collection of genes with their biological functions.<br>

<img src="http://www.kandurilab.org/bioinformatics/github/geneSCF/geneontology.png" alt="flowchart" width="300" height="180">
<br><br>
<a href="http://geneontology.org/page/ontology-documentation">More information geneontology</a>

<h4>Biocarta, REACTOME and KEGG</h4><br>

Collection of biological pathways.<br>

<h4>Output files</h4>

The output file will be tab-separated format (.tsv) with  ## columns.

1) Genes : List of genes involved in corresponding function.
2) 

<h4>References</h4>

Gene ontology: tool for the unification of biology. Nat Genet. May 2000;25(1):25-9.

Data, information, knowledge and principle: back to metabolism in KEGG
Nucl. Acids Res. (1 January 2014) 42 (D1): D199-D205 first published online November 7, 2013 doi:10.1093/nar/gkt1076

Croft D, Fabregat Mundo A, Haw R, Milacic, M, Weiser J, Wu G, Caudy M, Garapati P, Gillespie M, Kamdar MR, Jassal B, Jupe S, Matthews L, May B, Palatnik S, Rothfels K, Shamovsky V, Song H, Williams M, Birney E, Hermjakob H, Stein L and D’Eustachio P. The Reactome pathway knowledgebase. Nucleic Acids Res. PubMed

Monaco MK, Stein J, Naithani S, Wei S, Dharmawardhana P, Kumari S, Amarasinghe V, Youens-Clark K, Thomason J, Preece J, Pasternak S, Olson A, Jiao Y, Lu Z, Bolser D, Kerhornou A, Staines D, Walts B, Wu G, D’Eustachio P, Haw R, Croft D, Kersey PJ, Stein L, Jaiswal P, Ware D. Gramene 2013: comparative plant genomics resources. Nucleic Acids Res. PubMed

Holm, S. (1979). "A simple sequentially rejective multiple test procedure". Scandinavian Journal of Statistics 6 (2): 65–70. JSTOR 4615733. MR 538597.

Hommel, G. (1988). A stagewise rejective multiple test procedure based on a modified Bonferroni test. Biometrika, 75, 383¨C386.

Holm, S. (1979). A simple sequentially rejective multiple test procedure. Scandinavian Journal of Statistics, 6, 65¨C70.

Hochberg, Y. (1988). A sharper Bonferroni procedure for multiple tests of significance. Biometrika, 75, 800¨C803.

Benjamini, Y., and Hochberg, Y. (1995). Controlling the false discovery rate: a practical and powerful approach to multiple testing. Journal of the Royal Statistical Society Series B, 57, 289¨C300.

Benjamini, Y., and Yekutieli, D. (2001). The control of the false discovery rate in multiple testing under dependency. Annals of Statistics 29, 1165¨C1188.