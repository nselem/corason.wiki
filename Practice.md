# Taller Mérida  

## 1. Ensamblar genomas  

La plataforma [Patric](https://www.patricbrc.org/portal/portal/patric/Home) permite realizar ensamblado de genomas on line. Además puede hacer comparación del contenido genómico de diversas cepas.   

## 2. Anotar genomas  
Una vez que el genoma está ensamblado en contigs de nucleótidos, la plataforma [Rast](http://rast.nmpdr.org/) realiza la anotación del genoma en sus correspondientes secuencias de aminoácidos, y les asigna función según otros organismos parecidos.
Explora el genoma de *Streptomyces coelicolor*.
Descarga los aminoácidos y la lista de funciones.  
  
Ahora explora el genoma de lividans y realiza un blast de la enzima:  
MKTTDIRIAGLGTYIPEIVDARKAVALGLYDADDYEFYGWTGAAVADDMPAPDMAVAAARQAMERSALHPHDIDFHIHACGHEQGPEGWSPQHYILRHLTDRDVPSFRVWQACSGLIGSLELAACYLKAVPERSAALLTGADNVGTPNFNRWAFGIQNGVLGDGGSAILLSKSEGFASLLSINTGSTAEVEEQYRGTEPLFPPSLTVGRGMDFKERLAAAGGLEETVAEVVRRQGELRTEIALRTLAEAGLEPGDVTRVCHVFTGQESYLKVILDPMGLSPDQGLLDFGRNLGHMTVNDQIVGLTHLVETGQVGPGDHVLIVAHGGGVSITCAVVRIDQRPDWAAG 
¿qué enzima es?  
  
Finalmente, descarga un genoma de [NCBI](http://www.ncbi.nlm.nih.gov/) y anótalo. Es importante consultar el taxonomy Id para que RAST pueda realizar una anotación correcta.  

## 3. Minar genomas    
### 3.1 Antismash  
[antiSMASH](http://antismash.secondarymetabolites.org/) es una plataforma de minería genómica que busca similitud con una base de secuencias conocidas.  
Observa el resultado de la minería en antiSMASH del genoma de [S. coelicolor](http://antismash.secondarymetabolites.org/upload/1ba73d39-3e13-49b9-ab5b-de8e1fa4815c/index.html)
  
Ahora descarga el cluster de [arsenopolicétidos]( http://mibig.secondarymetabolites.org/repository/BGC0001283/index.html#cluster-1) anotado en MiBig y mínalo en antismash .  
### 3.2 EvoMining 
EvoMining es una plataforma de minería genómica inpirada en la evolución que localiza secuencias divergentes de familias de enzimas de metabolismo central que tengan alguna marca con enzimas de productos naturales.  

Ve a la [web de EvoMining](http://148.247.230.39/newevomining/new/evomining_web/index.html) y en el mapa de expansiones localiza *Streptomyces coelicolor* y las dos cepas de *Streptomyces lividans*.   
Tip: usar `ctrl + f` te ayuda a buscar rápido en una página web.  
     
Puedes utilizar EvoMining para tu propio set de datosdescargado el programa siguiendo las instrucciones de [Git hub Evomining](https://github.com/nselem/EvoMining/wiki )    
  
### 3.3 Corason    
[CORASON](https://github.com/nselem/EvoDivMet/wiki)  es un programa para buscar clusters relacionados a un cluster de interés al que llamaremos query-cluster.  

Consulta la página de [ejemplos](https://github.com/nselem/EvoDivMet/wiki/Examples) de CORASON.
¿Qué enzimas están en el core de estos clusters?  
¿Que organismo tiene dos clusters de sideróforos?    
  
Si deseas correr corason con tus propios datos sigue estas instrucciones.
[la guía de instalación ](https://github.com/nselem/EvoDivMet/wiki/Installation)
