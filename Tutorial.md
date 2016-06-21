# CORASON Manual
## CORe Analysis of Syntenic Orthologs Natural Product BGC 

Index
Required Files
Execute ClusterTools
- [[Examples]]
CORASON Tutorial

**$ corason.pl** -rast_ids rastIds -q query -s special_org [-hv] [-e_value query_evalue] [-c number_of_genes_on_cluster] [-b bit_score] [-e_cluster cluster_e_value] [-e_core core_e_value] [-l genome_selected] [-rescale number]

<table>
    <tr valign="top">
        <td width="25%">Box Plots<br><a href="http://bl.ocks.org/mbostock/4061502"><img width="133" src="http://d3js.org/ex/box.png"></a></td>
        <td width="25%">Bubble Chart<br><a href="http://bl.ocks.org/mbostock/4063269"><img width="133" src="http://d3js.org/ex/bubble.png"></a></td>
        <td width="25%">Bullet Charts<br><a href="http://bl.ocks.org/mbostock/4061961"><img width="133" src="http://d3js.org/ex/bullet.png"></a></td>
        <td width="25%">Calendar View<br><a href="http://bl.ocks.org/mbostock/4063318"><img width="133" src="http://d3js.org/ex/calendar.png"></a></td>
    </tr>
</table>

<table>
<tr>
<td> <b> Argument </b></td>
<td> <b>Default </b></td>
<td><b> Description</b> </td>
</tr>

<tr>
<td> --rast_ids </td>
<td>          Required (No Default)</td>
<td>RAST ids tab-separated table  
Columns: Job id\tGenome id\tOrganism name </td>
</tr>
<tr>
<td>--queryfile,-q </td>
<td>Required (No default) </td>
<td> Aminoacid sequence on fasta file</td>
</tr>


<tr>
<td>--special_org,-s </td>
<td>Required (No default) </td>
<td>Job Id (from RAST) for the cluster where your query belongs </td>
</tr>


<tr>
<td>--e_value </td>
<td> 1E-15 (float) </td>
<td>E value. Minimal for a gene to be considered a hit </td>
</tr>

<tr>
<td>--bitscore,-b</td>
<td>Default: 0 (Positive integer) </td>
<td> After one run look into file .BLAST.pre to be more restrictive on hits</td>
</tr>

<tr>
<td>--cluster_radio -c</td>
<td> 10 (Positive integer)</td>
<td> Number of genes in the neighborhood to analize </td>
</tr>

<tr>
<td> --e_cluster</td>
<td> 1E-3 (float) </td>
<td>  e-value for sequences from reference cluster, values above it will be colored</td>
</tr>

<tr>
<td> --e_core </td>
<td> 1E-3 (float)</td>
<td> e-value for Best Bidirectional Hits used to cunstruct genomic core from clusters </td>
</tr>

<tr>
<td> --list </td>
<td> ls GENOME/*.faa </td>
<td> (string separated by "," or ":". 
       Example 1,2,4:6 produce a search on genomes 1,2,4,5,6)
                        Leaving this option empty will conduce to search on all genomes in GENOME directory </td>
</tr>

<tr>
<td>--rescale,r </td>
<td> 85000 (integer)</td>
<td>Increasing this number will show a bigger cluster region with smaller genes. </td>
</tr>

<tr>
<td> --verbose,v</td>
<td> 0 </td>
<td> If you would like to read more output from scripts. 
     Most of the time only useful if you would like script debugging</td>
</tr>
<tr>
<td> --help,h</td>
<td> 0 </td>
<td> Short help about arguments. </td>
</tr>
</table>             .

****Remarks:****
For float values (as e_value, e_core etc) 0.001 will work, but .001 won't do it.




TUTORIAL 
This is a detailed CORASON tutorial to find syntenic clusters and sort them phylogenetically.

Genome Database
CORASON genome database has 1233 genomes annotated by RAST
Additionally MIBIG clusters from natural products has been added


3. Genomic Database
Saving time by manually choosing just a few organisms from genome database.
Set $LIST=”num1,num2,...numn”

Installing a new genome database
Dependencies MyRast (tested on ubuntu)

Creación de base de datos.
Input: RAST.IDs
RAST user password

El usuario y el password de RAST de donde serán descargados los genomas deben estar en globals en las variables PASS USER.
Los archivos descargados se numerarán según su orden de archivo RAST.IDs e.g. los archivos de anotaciones correspondientes al JobId 288178 se descargarán como 1.faa y 1.txt. Los archivos correspondientes a 288231 como 3.faa, 3.txt.


Para agregar genomas a la base de datos:
Agregas su descripciòn en el archivo RAST.IDs
Guardas el archivo de RAST faa y txt en el folder GENOMAS, usando el nùmero de lìnea del ARCHIVO RAST.IDs

CORASON input required files

To use CORASON you have to modify an archive named globals.pm. It’s a text file, so you can modify it with your prefered text editor. Or use nano. 

file.query, globals.pm

2.1 file.query


A single protein fasta file that contains your query protein. Filename extension .query is mandatory.


2.2 File globals.pm

##### Reference genome and query
$SPECIAL_ORG="1235"; ## Reference organism having a known BGC, will be used as reference for BGC homology
$QUERIES="enediyene.query";

##### Homology search parameters
$e="0.000000000000000000001";           #sss1E-15        # E value. Minimal for a gene to be considered a hit.
$BITSCORE="2000"; ## Revisar el archivo .BLAST.pre para tener idea de este parámetro.
$CLUSTER_RATIO="15"; #number of genes in the neighborhood to be analized
$eCluster="0.00001";            #Evalue for the search of queries (from reference organism) homologies, values above this will be colored
$eCore="0.00001";               #Evalue for the search of ortholog groups within the collection of BGCs

##### db management
$RAST_IDs="RAST.IDs";
$BLAST_CALL="";
$DOWNLOAD="0";                  #1 If you need to download The files needed for the script from RAST 0 if you already have downloaded your genomes database
$USER="nselem35";               #If you are going to download files
$PASS="q8Vf6ib";                #password for RAST account
$FORMAT_DB="1";                 #here you put 0 if  the genomes DB is already formatted and 1 if you want to reformat the whole DB


#####working directory.. for most cases do not touch
$NAME="ClusterTools4";                                  ##Name of the group (Taxa, gender etc)
$BLAST="$NAME.blast";
#$dir="/Users/FBG/Desktop/ClusterTools1/$NAME";         ##The path of your directory
$dir="/Users/FBG/Desktop/$NAME";                ##The path of your directory

#####for second round of analysis with selected genomes
$LIST = "1235,310,318,487,515,520,522,604,705,840";                                     ##Wich genomes would you process in case you might, otherwise left empty for whole DB search    
#$LIST= "983,1013,984,985,1016,413,411,946,1005,924,1007,1243,1022,408,1246,1245,68,69,70,928,328,529,586,542,759,609,824,50,12,312,415,414,425,418,416,417,814,478,531,490,484,485,491,506,536,533,762,477,516,780,546,495,555,526,472,763,672,494,838,789,492,708,812,520,840,515,501,604";
$NUM = `wc -l < $RAST_IDs`;
chomp $NUM;
$NUM=int($NUM);
#the number of genomes to be analized in case you used the option $LIST, comment if $LIST is empty
#$NUM="";


#Window size
$RESCALE=85000;              ## Adjust horizontal size on arrows (genes) if greater then arrows are smaller and you will see more genes.

3. Execute ClusterTools
Script: perl CoreCluster.pl
Once you have written your preferences on the globals.pm file just run on terminal
$perl CoreCluster.pl

4. Outputs
Files: RightNames.txt, Concatenados.svg, NAME/FUNCTION

RightNames.txt
This file is the core-cluster concatenated fasta file.

Concatenados.svg
This is the browsable graphic of your related clusters.
NAME/FUNCTION


5. Installation
Dependencias: módulo de perl SVG 
Para instalarlo en MAC OS X 10.6.8
$sudo perl -MCPAN -e shell
$install SVG

6. CORASON architecture 
GENOMES
RAST.IDs

CoreCluster.pl            
1_Context_text.pl        
Concatenador.pl            
ReadingInputs.pl        
header.pl
1_MakeBlast.pl            
Rename_Ids_Star_Tree.pl        
header2.pl
2.Batch_RetrieveFiles.pl    
EliminadorLineas.pl        
SearchAminoacidsFromCore.pl    
multiAlign_gb.pl
2_OrthoGroups.pl            
allvsall.pl
ChangeName.pl            
ReadReaccion.pl            
changeNamesWC.pl
RenamePrincipalHits.pl
readTree.pl
converter.pl
3_Draw.pl            

Get line number on RAST.IDs for the organism on the query file.
$ grep -n 'org' RAST.IDs

Example
$ grep -n 'coelicolor' RAST.IDs
515:242137    6666666.112876    Streptomyces coelicolor A3(2) NC_003888.3    515


Pendientes:

 Warning si no existe algún gen del cluster
If especial Org=” ” y no hay  
Poder buscar 
Plan con Vero, probarlo, compararlo, limpiarlo, escribir paper.


Examples

Core Genome cycamide
Si no da core, por que puede ser que no de un core.
