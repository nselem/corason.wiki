# Examples
`$ corason.pl -rast_ids rastIds -q query -s special_org `

## DesD 
# query DesD.query Special Org (Streptomyces coelicolor) 
  Optional arguments: Default
<table>
    <tr valign="top">
        <td width="50%"><b>Main Hits Tree</b><a href="http://148.247.230.39/newevomining/new/evomining_web/CORASON/DesD_PrincipalHits.svg"><img width="400" height="400" src="http://148.247.230.39/newevomining/new/evomining_web/CORASON/DesD_PrincipalHits.svg"></a></td>
        <td width="50%"><b>Clusters</b><a href="http://148.247.230.39/newevomining/new/evomining_web/CORASON/DesDFull.svg"><img width="400" height="500" src="http://148.247.230.39/newevomining/new/evomining_web/CORASON/DesDFull.svg"></a></td>
</tr>
</table>


# Bitscore
To restrict cluster-hits number  
`$ corason.pl -rast_ids rastIds -q query -s special_org -b 700 `

# Number of genes on cluster
`$ corason.pl -rast_ids rastIds -q query -s special_org -c number_of_genes_on_cluster -b bit_score`
To restrict cluster-hits number

# rescale windows size
`$ corason.pl -rast_ids rastIds -q query -s special_org -c number_of_genes_on_cluster -b bit_score -rescale 100000`

To restrict cluster-hits number
# Chose only certain organisms
`$ corason.pl -rast_ids rastIds -q query -s special_org -c number_of_genes_on_cluster -b bit_score -rescale 100000  -l `

<table>
    <tr valign="top">
        <td width="50%"> Core-Cluster Tree <a href="http://148.247.230.39/newevomining/new/evomining_web/CORASON/DesD_BGC.svg"><img width="400" height="500" src="http://148.247.230.39/newevomining/new/evomining_web/CORASON/DesD_BGC.svg"></a></td>
        <td width="50%">Clusters<a href="http://148.247.230.39/newevomining/new/evomining_web/CORASON/DesD.svg"><img width="400" height="500" src="http://148.247.230.39/newevomining/new/evomining_web/CORASON/DesD.svg"></a></td>
</tr>
</table>
