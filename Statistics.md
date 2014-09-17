A Fisher's Exact Test is used to find the p-value of enriched biological functions for set of genes using available PERL modules.  


<table><tr><td></td><td>User supplied genes</td><td>Background genes</td><td></td></tr>
<tr><td>Involved in Pathway</td><td>n11</td><td>n12</td><td>n1p</td><tr>
<tr><td>Not involved in Pathway</td><td>n21</td><td>n22</td><td>n2p</td><tr>
<tr><td></td><td>np1</td><td>np2</td><td>npp (Default: 30,000 [PMID:15496913])</td><tr>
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

n22 = N - [ _k_+_d_ ] = All genes from the genome (background=30,000) except those involved in specific biological function and deregulated ; 

npp = _N_ ; All genes from the genome (background=30,000).

