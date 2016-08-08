# CORASON Manual
## CORe Analysis of Syntenic Orthologs Natural Product BGC 

Index
Required Files
Execute ClusterTools
- [[Examples]]
CORASON Tutorial

`$ corason.pl -rast_ids rastIds -q query -s special_org [-hv] [-e_value query_evalue] [-c number_of_genes_on_cluster] [-b bit_score] [-e_cluster cluster_e_value] [-e_core core_e_value] [-l genome_selected] [-rescale number] `

<table>
    <tr valign="top">
        <td width="25%">DesD<br><a href="http://bl.ocks.org/mbostock/4061502"><img width="133" high="300" src="http://148.247.230.39/newevomining/new/evomining_web/CORASON/DesD_PrincipalHits.svg"></a></td>
        <td width="25%"> <br><a href="http://bl.ocks.org/mbostock/4063269"><img width="133" src="http://148.247.230.39/newevomining/new/evomining_web/CORASON/DesDFull.svg"></a></td>
        <td width="25%">DesD reduced<br><a href="http://bl.ocks.org/mbostock/4061961"><img width="133" src="http://148.247.230.39/newevomining/new/evomining_web/CORASON/DesD_BGC.svg"></a></td>
        <td width="25%"> <br><a href="http://bl.ocks.org/mbostock/4063318"><img width="133" src="http://148.247.230.39/newevomining/new/evomining_web/CORASON/DesD.svg"></a></td>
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




# TUTORIAL   
This is a detailed CORASON tutorial to find syntenic clusters and sort them phylogenetically.

When we run the commands:  
`$ docker run -i -t -v /mypath/mydir:/usr/src/CORASON nselem/evodivmet /bin/bash`  
`$ corason.pl -q DesC.query -rast_ids RAST_CORASON -s 242137` 

First we are opening a docker container that has CORASON installed, and second we are runing CORASON with arguments: 

- Query file (-q): DesC.query  
- Rast Ids file (-rast_ids): RAST.IDs
- Special organism (-s): 242137
 
Where special organism number is the corresponding RAST JobId from example CORASON genome database. On this tutorial  
 has 14 Actinobacteria genomes annotated by RAST. 


1. Input Files
2. Required arguments
3. Optional Arguments


Rast Ids rast_ids
special_org
query


Genome Database


List  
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

file.query  

A single protein fasta file that contains your query protein. Filename extension .query is mandatory.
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
