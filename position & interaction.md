Degree of position conservation of each potential variants was analyzed through various in silico tools by providing them the FASTA format sequence

**1. ConSurf**
ConSurf is a web based tool used to evaluate the evolutionary conservation of nucleic acids and amino acids through MSA analysis. It calculates the probabilistic evolutionary rate per site in the MSA by considering homologues phylogenetic relationship. These homologues are retrieved through hidden Markov model search tool (Yariv et al., 2023).

**2. NCBI Conserved Domain Database**
CDD is a web server used to observe the location of conserved protein domains, motifs and other functional sites (Yang et al., 2020). Through CDD we observed FAS gene death domain and ligand binding domain to analyze conserved positions in the sequence.

**3.MusiteDeep**
Potential variants positions were further analyzed to determine if they are involved in post translational modifications (PTMs). For this purpose we used MusiteDeep. It is a web based server that works on deep learning models to predict and visualize PTM sites in proteins (Wang et al., 2020)

**4. PROSITE**
PROSITE (Sigrist et al., 2013) tool was used to analyze the FAS and FSALG families, domains and other functional sites. It provides analysis results by integrating ProRule, which is a collection of rules that enhance the prediction power by suggesting functionally critical amino acids (Sigrist et al., 2005).


***Interaction analysis***


**1. Protein-Protein interaction**
PPI analysis was performed using GeneMANIA (Warde-Farley et al., 2010). It provided the best interacting genes with FAS and FASLG. This analysis helped to further explore the effects of FAS/FALG mutations on neighboring genes that also participate in apoptotic signaling pathway.

**2. Protein-ligand interaction**
PLI analysis was performed on COACH web server that make predictions by two methods, structure based algorithm (TM-SITE) and sequence specific alignment (S-SITE) (Yang et al., 2013). FAS and FASLG gene sequence was provided as input query.

