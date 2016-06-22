Flow chart  
![CORASONflow](https://github.com/nselem/EvoDivMet/blob/master/IMAGES/CORASONFlow.png)

CORASON will do for you the following steps:  
- Look for clusters with an homolog of your protein query (1_Context_text.pl)  
- Extract from those clusters the ones that share at least other homolog with your cluster query (ReadingInputs.pl)  
- Look for the conserved proteins on this clusters (perl 2_OrthoGroups.pl)  
- Align, shave and concatenate the core cluster proteins on a fasta file ready to MrBayes.  
- Create a quick tree with the genomic core of clusters.  
- Draw an SVG file of the hit-clusters sorted according to core genomic tree (3_Draw.pl)  




