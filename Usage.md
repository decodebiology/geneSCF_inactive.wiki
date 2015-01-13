<a href="https://github.com/santhilalsubhash/geneSCF/wiki/GeneSCF-Introduction">&#60;BACK</a>&#32;&#124;&#32;<a href="https://github.com/santhilalsubhash/geneSCF/wiki">HOME&#62;</a>&#32;&#124;&#32;<a href="https://github.com/santhilalsubhash/geneSCF/wiki/GeneSCF-Output">NEXT&#62;</a>
<br>

# Gene Set Clustering based on Functional annotation
----------------------------------------------------------------------------


## INSTALL

No installation required

## Run test dataset

 Run command

_./test_geneSCF_

You will get output in './test/output/' directory.


## Usage

./geneSCF &lt;OPTIONS&gt;&#32;&#32; -i=&lt;INPUT FILE&gt;&#32;&#32; -o=&lt;OUTPUT PATH/FOLDER&gt;&#32;&#32; -db=&lt;GO_all|GO_BP|GO_MF|GO_CC|KEGG|REACTOME&gt;

###### OPTIONS
<table cellpadding="10" cellspacing="10" style="width: 100%;">
<tr><th>Parameters</th><th>Description</th></tr>
<tr><td>[-i= | --infile=]</td><td>Input file contains list of Entrez GeneIDs or OFFICIAL GENE SYMBOLS.
			The genes must be new lines seperated (One gene per line).</td></tr>

<tr><td>[-t= | --gtype=]</td><td>Type of input in the provided list either Entrez GeneIDs 'gid'
			or OFFICIAL GENE SYMBOLS 'sym' (Without quotes, default: sym).</td></tr>

<tr><td>[-db= | --database=]</td><td>Database you want to find gene enrichment which is either 
			geneontology 'GO_all' or geneontology-biological_process 
			'GO_BP' or geneontology-molecular_function 'GO_MF' or 
			geneontology-cellular_components 'GO_CC' or kegg 'KEGG' or 
			reactome 'REACTOME' (Without quotes).Soon updating with BIOCARTA.</td></tr>

<tr><td>[-o= | --outpath=]</td><td>Path to save output file. The output will be with saved in the 
			provided location as {INPUT_FILE_NAME}_{database}_functional_classification.tsv 
			(tab-seperated file).</td></tr>

<tr><td>[-bg= | --background=]</td><td>Total background genes to consider (default : 30000).</td></tr>

<tr><td>[-h | --help]</td><td>For displaying this help page.</td></tr>

</table>
###### Cite using

Link: https://github.com/santhilalsubhash/geneSCF.git<br>
Author: Santhilal Subhash

<br>
<a href="https://github.com/santhilalsubhash/geneSCF/wiki/GeneSCF-Introduction">&#60;BACK</a>&#32;&#124;&#32;<a href="https://github.com/santhilalsubhash/geneSCF/wiki">HOME&#62;</a>&#32;&#124;&#32;<a href="https://github.com/santhilalsubhash/geneSCF/wiki/Statistical-methods-used">NEXT&#62;</a>
