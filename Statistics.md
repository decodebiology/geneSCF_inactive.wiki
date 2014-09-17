A Fisher's Exact Test is used to find the p-value of enriched biological functions for set of genes using available PERL modules.  


<table><tr><td></td><td>User supplied genes</td><td>Background genes</td><td></td></tr>
<tr><td>Involved in Pathway</td><td>n11</td><td>n12</td><td>n1p</td><tr>
<tr><td>Not involved in Pathway</td><td>n21</td><td>n22</td><td>n2p</td><tr>
<tr><td></td><td>np1</td><td>np2</td><td>npp (Default: 30,000 [PMID:15496913])</td><tr>
</table>

Where,
x=Overlapped genes
d=total deregulated gene (User supplied gene list)
k=genes involved in specific KEGG pathway
N=total genes in background

n11 = x
n21=d-x
n12=K-x
n22=N-d-k+m
npp=N 