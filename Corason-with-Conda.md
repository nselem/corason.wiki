`git clone https://github.com/nselem/corason.git  `  
`cd corason  `  

`conda env create -f corason.yml  `  
`conda activate corason  `

`tar -xvzf EXAMPLE.tar.gz  `
`mv EXAMPLE/* .  `

`CORASON/corason.pl -q ctg2_515.query -rast_ids Example.Ids -s 501926 -conda   ` 

`firefox ctg2_515.query-output/Joined.svg `
