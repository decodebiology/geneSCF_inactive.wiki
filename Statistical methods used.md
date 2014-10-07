<a href="https://github.com/santhilalsubhash/geneSCF/wiki/GeneSCF-Output">&#60;BACK</a>&#32;&#124;&#32;<a href="https://github.com/santhilalsubhash/geneSCF/wiki">HOME&#62;</a>&#32;&#124;&#32;<a href="https://github.com/santhilalsubhash/geneSCF/wiki/References">NEXT&#62;</a>
<br>

## P-value calculation

A Fisher's Exact Test is used to find the p-value of enriched biological functions for set of genes using available PERL modules [<a href="http://www.ncbi.nlm.nih.gov/pubmed/19033363" target=new>PMID:19033363</a>].  


<table><tr><td></td><td>User supplied genes</td><td>Background genes</td><td></td></tr>
<tr><td>Involved in Pathway</td><td>n11</td><td>n12</td><td>n1p</td><tr>
<tr><td>Not involved in Pathway</td><td>n21</td><td>n22</td><td>n2p</td><tr>
<tr><td></td><td>np1</td><td>np2</td><td>npp</td><tr>
</table>

Where,

_d_ = total deregulated gene (User supplied gene list)

_x_ = User supplied genes involved in specific biological function

_k_ = genes involved in specific biological function

_N_ = total genes in background

________________________________________________________________________________________________________

n11 = _x_ = User supplied genes involved in specific biological function ; 
 
n21 = _d_-_x_ = User supplied genes NOT involved in specific biological function ; 

n12 = _k_ = Total genes in specific biological function ; 

n22 = _N_ - [ _k_+_d_ ] = All genes from the genome (Background Default: 30,000 [<a href="http://www.ncbi.nlm.nih.gov/pubmed/?term=15496913" target="new">PMID:15496913</a>]) except those involved in specific biological function and deregulated ; 

npp = _N_ ; All genes from the genome (background=30,000).

<b>PERL function:</b> <i><b>calculateStatistic</b>( n11, n1p, np1, npp ) </i>

## False discovery rate

This tool uses different methods to correct the above P-values using available PERL modules. The list of modules used is:

<table><tr><th></th><th>Method</th><th>PERL function</th></tr>
<tr><td>1.</td><td> Benjamini and Hochberg </td><td><i><b>BH</b>(array[p-value])</i></td></tr>
<tr><td>2.</td><td> Hommel singlewise process </td><td><i><b>holm</b>(array[p-value])</i></td></tr>
<tr><td>3.</td><td> Bonferroni single-step process </td><td><i><b>bonferroni</b>(array[p-value])</i></td></tr>
<tr><td>4.</td><td> Hommel singlewise process </td><td><i><b>hommel</b>(array[p-value])</i></td></tr>
<tr><td>5.</td><td> Hochberg step-up process </td><td><i><b>hochberg</b>(array[p-value])</i></td></tr>
<tr><td>6.</td><td> Benjamini and Yekutieli </td><td><i><b>BY</b>(array[p-value])</i></td></tr>
</table>




<br>
<a href="https://github.com/santhilalsubhash/geneSCF/wiki/GeneSCF-Output">&#60;BACK</a>&#32;&#124;&#32;<a href="https://github.com/santhilalsubhash/geneSCF/wiki">HOME&#62;</a>&#32;&#124;&#32;<a href="https://github.com/santhilalsubhash/geneSCF/wiki/References">NEXT&#62;</a>