## Welcome to the EvoDivMet wiki!

[[https://github.com/nselem/EvoDivMet/blob/master/IMAGES/ClusterDesD.png]]  
  
#**CORASON-BGC** 
#### CORe Analysis of Syntenic Orthologs to prioritize Natural Product-Biosynthetic Gene Cluster  
by Cruz-Morales Pablo and Sélem-Mojica Nelly  

CORASON is a visual tool that searches for gene clusters similar to a given one, if these clusters have a genomic core, CORASON sorts them phylogenetically according to it. CORASON outputs are newick trees, a core functional report and SVG files, which among being scalable graphics, also allows to display metadata such as gene function and genome coordinates facilitating genomic analysis.  

- Usage  
Please consult [Installation guide] (https://github.com/nselem/EvoDivMet/blob/master/README.md) and [[Tutorial]]  
- Introduction  
Given a reference cluster CORASON helps you find similar clusters colouring them according to its identity percentage. Starting with a query protein sequence that belongs to a query-cluster CORASON will find on a Bacterial genome database, hit-clusters with an ortholog of the query-protein and that in addition, this hit-clusters contains at least another sequence with an ortholog on the query-cluster. If exists a genomic core of hit-clusters its sequences will be concatenated and a phylogenetic tree will be constructed according to this aminoacid matrix, finally a report about enzyme core functionality will be provided.

 EvoMining allows identification of potentially divergent sequences from an expanded enzyme family, evominig-hits can be processed by CORASON  to identify variation on its cluster, so on perspective EvoMining and CORASON together can help to prioritize clusters that may be involved on chemical novelty. 

# Evomining
### Previous EvoDivMet work
[Evomining] (http://148.247.230.39/newevomining/new/evomining_web/index.html) is a functional phylogenomics method for identification of expanded, re-purposed enzyme families, with the potential to catalyse new conversions in natural product biosynthesis.   
  
[[[https://github.com/nselem/EvoDivMet/blob/master/IMAGES/EvominingTree.png|alt="EvoMiningTree"]]](http://148.247.230.39/newevomining/new/evomining_web/index.html)

### EvoDivMet work on genome mining  
[EvoMining: biosynthetic gene clusters allows discovery of arseno-organic metabolites] (http://gbe.oxfordjournals.org/content/early/2016/06/10/gbe.evw125.abstract)   
[Evomining news] (https://codigof.mx/evomining-plataforma-bioinformatica-mexicano-desarrollar-nuevos-antibioticos/)   

### Reviews on genome Mining
[Ziemert et al, June 2016] (http://pubs.rsc.org/en/Content/ArticleLanding/2016/NP/C6NP00025H#!divAbstract)  
[Marnix & Fischbach, 2015] (http://www.nature.com/nchembio/journal/v11/n9/full/nchembio.1884.html)  
[The Secondary Metabolite Bioinformatics Portal] (http://www.secondarymetabolites.org/mining/)  