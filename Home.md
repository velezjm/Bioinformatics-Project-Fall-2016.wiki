MODULES AVAILABLE IN NEWTON:  https://newton.utk.edu/doc/Documentation/ManagingYourEnvironmentWithModules
 
1. Assemble Cenococcum geophilum sequencing results files into a single FASTA file
	a. http://www.dnabaser.com/download/Abi-to-Fasta-converter/abi-to-fasta-converter.html 
	b. Assembled into single FASTA file using DNA Baser Assembler

2. Log into Newton (UTK login and password)
	a. using PuTTY shell

3. Make a directory for the project: 

`mkdir cenogeo
mkdir 1_alignment`

4. Transfer FASTA file to Newton  

   a. Transferred using WinSCP

5. Request necessary memory and node needed to run project 

`qrsh -pe threads 2 -l mem=4G`

6. Load needed modules: 
	
`module load biopython/1.58
module load clustalw/2.0.12`

7. Align sequences using ClustalW command:

`clustalw2 -infile=CG_Sequencing_FASTA.fasta`

8. Display phylogenetic tree based on ClustalW alignment using Newick tree format – looks at distance between trees and nested parenthesis
	a. Script name: 
`nano tree.py`

	b. tree.py code:  

`from Bio import Phylo
tree = Phylo.read("CG_Sequencing_FASTA.dnd", "newick")
Phylo.draw_ascii(tree)`

9. Transfer generated .aln file to desktop via WinSCP

R FUNCTIONS IN RSTUDIO

10. Install CRAN seqinr package into R
	a. https://r-forge.r-project.org/R/?group_id=220 
	
`install.packages("seqinr", repos="http://R-Forge.R-project.org")`

11. Install msa package: 

`source("http://www.bioconductor.org/biocLite.R") biocLite("msa")`

12. Attach package to workspace

`require(“seqinr”)
require(“msa”)`

13. Load .aln file into R

`cgalign <- read.alignment("\\Users\\ekf\\Desktop\\CG Sequences\\CG_Sequencing_FASTA.aln", format="clustal")`

14. Install CRAN ape package in RStudio by going to Tools - Install Packages – ape

`require(“ape”)`

15. Install phangorn package in RStudio by going to Tools - Install Packages - phangorn

`require(phangorn)`

16. Install igraph package in RStudio by going to Tools - Install igraph

17. Phylogenetic Tree Generation - load and confirm that you have the file you need to work with 

`read.dna("CG_Sequencing_FASTA.aln", format = "clustal", skip = 0, nlines = 0, comment.char = "#", as.character = FALSE, as.matrix = NULL)`

`ceno.geo.aln.phydat=read.phyDat("\\Users\\ekf\\Desktop\\CG Sequences\\CG_Sequencing_FASTA.aln", format="clustal")`

`summary(ceno.geo.aln.phydat)[1:5,]`

> > Length         Class    Mode     

> > CG_12.4 "135"  "-none-" "numeric"

> > CG_12.5 "135"  "-none-" "numeric"

> > CG_12.6 "135"  "-none-" "numeric"

> > CG_13.1 "135"  "-none-" "numeric"

> > CG_6.2  "135"  "-none-" "numeric"

18.  Neighbor Joining phylogeny using NJ() from ape:

`ceno.geo.phydat.dist=dist.ml(ceno.geo.aln.phydat)

ceno.geo.NJ=NJ(ceno.geo.phydat.dist)

plot.phylo(ceno.geo.NJ, use.edge.length=FALSE, cex=0.8)`

19. Parsimony algorithm (best phylogeny = minimum base pair changes): 

`plot.phylo(ceno.geo.pars,use.edge.length = FALSE, cex=0.8)`

20. GENEious Phylogenetic Tree using ClustalW File:
	a. Settings in Geneious Tree Builder: 

> Genetic Distance Model:  Tamura-Nei
>
> Tree Build Method:  Neighbor-Joining
>
> Outgroup:  No Outgroup