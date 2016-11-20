MODULES IN NEWTON:  https://newton.utk.edu/doc/Documentation/ManagingYourEnvironmentWithModules 
Need:
module load biopython/1.58
module load clustalw/2.0.12
module load sra-tools trimmomatic bwa fastqc

1.	Load CG genome 1.58
a.	mkdir cenogeo
b.	mkdir cgreference 
c.	cd cgreference
d.	From ftp://ftp.ncbi.nlm.nih.gov/genomes/all/GCA_001692895.1_Cenococcum_geophilum_1.58_v2.0 
i.	wget ftp://ftp.ncbi.nlm.nih.gov/genomes/all/GCA_001692895.1_Cenococcum_geophilum_1.58_v2.0/GCA_001692895.1_Cenococcum_geophilum_1.58_v2.0_genomic.fna.gz
e.	gunzip GCA_001692895.1_Cenococcum_geophilum_1.58_v2.0/GCA_001692895.1_Cenococcum_geophilum_1.58_v2.0_genomic.fna.gz
2.	Load CG sequencing results
a.	Transferred abi files using WinSCP
b.	http://www.dnabaser.com/download/Abi-to-Fasta-converter/abi-to-fasta-converter.html 
c.	Assembled into single FASTA file using DNA Baser Assembler
3.	Align sequences to reference genome 1.58
ClustalW Alignment command:
clustalw2 -infile=CG_Sequencing_FASTA.fasta
4.	Display phylogenetic tree based on clustalW alignment using Newick tree format – looks at distance between trees and nested parenthesis 
a.	tree.py code:  
i.	from Bio import Phylo
tree = Phylo.read("CG_Sequencing_FASTA.dnd", "newick")
Phylo.draw_ascii(tree)


 

5.	Transfer .aln file to desktop via WinSCP
R FUNCTIONS
6.	Install CRAN seqinr package into R
a.	http://stackoverflow.com/questions/7027288/error-could-not-find-function-in-r 
b.	install.packages("seqinr", repos="http://R-Forge.R-project.org")
i.	https://r-forge.r-project.org/R/?group_id=220 
7.	Install msa package: 
a.	source("http://www.bioconductor.org/biocLite.R") biocLite("msa")
8.	Attach package to workspace
a.	require(“seqinr”)
b.	require(“msa”)
9.	Load .aln file into R
a.	cgalign <- read.alignment("\\Users\\ekf\\Desktop\\CG Sequences\\CG_Sequencing_FASTA.aln", format="clustal")
10.	Install CRAN ape package using Tools - Install Packages – ape
11.	require(“ape”)
12.	Install phangorn package
13.	require(phangorn)
14.	Install igraph package
15.	read.dna("CG_Sequencing_FASTA.aln", format = "clustal", skip = 0, nlines = 0, comment.char = "#", as.character = FALSE, as.matrix = NULL)
a.	Results:
 
16.	ceno.geo.aln.phydat=read.phyDat("\\Users\\ekf\\Desktop\\CG Sequences\\CG_Sequencing_FASTA.aln", format="clustal")
17.	summary(ceno.geo.aln.phydat)[1:5,]
       Length Class    Mode     
CG_12.4 "135"  "-none-" "numeric"
CG_12.5 "135"  "-none-" "numeric"
CG_12.6 "135"  "-none-" "numeric"
CG_13.1 "135"  "-none-" "numeric"
CG_6.2  "135"  "-none-" "numeric"
18.	Neighbor Joining phylogeny using NJ() from ape:
a.	ceno.geo.phydat.dist=dist.ml(ceno.geo.aln.phydat)
b.	ceno.geo.NJ=NJ(ceno.geo.phydat.dist)
c.	plot.phylo(ceno.geo.NJ, use.edge.length=FALSE, cex=0.8)
d.	Results: 
19.	Parsimony algorithm (best phylogeny = minimum base pair changes): 
a.	plot.phylo(ceno.geo.pars,use.edge.length = FALSE, cex=0.8)
b.	Results: 
20.	GENEious Phylogenetic Tree using ClustalW File:
a.	Settings: