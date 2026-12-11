Degree of position conservation of each potential variants was analyzed through various in silico tools by providing them the FASTA format sequence

**1. ConSurf**
ConSurf is a web based tool used to evaluate the evolutionary conservation of nucleic acids and amino acids through MSA analysis. It calculates the probabilistic evolutionary rate per site in the MSA by considering homologues phylogenetic relationship. These homologues are retrieved through hidden Markov model search tool (Yariv et al., 2023).

Result:
Through stability analysis and Mutpred2 ( >0.45) predictions, a total of 48 variants were selected, excluding those with score below the threshold as well as variants located in the signal peptide region (1-25 amino acid residues). The positions of these variants were analyzed by using ConSurf server. The results predicted that these variants were located at 30 positions across the protein, all of which founded to be highly conserved. Among these 21 positions (C101, C119, C127, C85, C135, C140, C149, C157, C165, C59, C63, C73, F134, E114, G112, R250, E272, M240, D260, I259, V245) showed a score of 9 on conservation scale. Six positions (E116, T125, I262, Q276, I310, V275) had a score of 8. And 2 positions (L242, N132) scored 7 on conservation scale (Figure 4.5). These conserved positions were further analyzed to screen the most potentially deleterious substitutions among these 48 predicted. Further evolutionary and phylogenetic conservation based analysis, for the evaluation of their structural and functional effects were performed.


**2. NCBI Conserved Domain Database**
CDD is a web server used to observe the location of conserved protein domains, motifs and other functional sites (Yang et al., 2020). Through CDD we observed FAS gene death domain and ligand binding domain to analyze conserved positions in the sequence.

Result:
NCBI conserved domain analysis revealed that 19 of these 30 variants were located in the highly conserved domain cd10579 (ligand binding region) while the remaining variants were in the conserved death domain ; cd08316 (death domain). Position C59 was identified as conserved in the CRD1 region of FAS protein.

**3. MusiteDeep**
Potential variants positions were further analyzed to determine if they are involved in post translational modifications (PTMs). For this purpose we used MusiteDeep. It is a web based server that works on deep learning models to predict and visualize PTM sites in proteins (Wang et al., 2020)

Result:
MusiteDeep was used to analyze the post translational modifications of these variants with a default threshold of 0.5. The PTM results were not significant enough to support any evaluation so further PTM analysis was made through PROSITE tool

**4. PROSITE**
PROSITE (Sigrist et al., 2013) tool was used to analyze the FAS and FSALG families, domains and other functional sites. It provides analysis results by integrating ProRule, which is a collection of rules that enhance the prediction power by suggesting functionally critical amino acids.

Result:
PROSITE analysis revealed one of the most important PTM in FAS protein: disulfide bonds that are involved in maintaining conserved structure of death inducing proteins, especially in their extra cellular domains that are enriched with cysteine moieties. The results predicted the six disulfide bonds in ECD of the death receptor: C104→C119, C85→101, C107→127, C129→143, C146→157 and C149→165.
Variants occurring at C85, C119, C127, C157, C149 and C165 positions were already among the highest scoring mutations in our analysis, based on a set of functional, structural and conservation predictions computational tools. Whereas variants at C104, C129, C143, and C146 positions were filtered out in initial pathogenicity screening by 12 in silico tools


***Interaction analysis***


**1. Protein-Protein interaction**
Protein protein interaction (PPI):
PPI analysis was performed using GeneMANIA (Warde-Farley et al., 2010). It provided the best interacting genes with FAS and FASLG. This analysis helped to further explore the effects of FAS/FALG mutations on neighboring genes that also participate in apoptotic signaling pathway.
PPI analysis using GeneMANIA identified closely related genes to FAS, including FASLG, FADD, CASP8, TRADD, CASP8, CASP10 and CFLAR. All of the genes were involved in extrinsic apoptotic pathway, so mutations in ECD of FAS could significantly interrupt their functions as well, disrupting the whole process of cytokine-mediated apoptosis.

**2. Protein-ligand interaction**
PLI analysis was performed on COACH web server that make predictions by two methods, structure based algorithm (TM-SITE) and sequence specific alignment (S-SITE) (Yang et al., 2013). FAS and FASLG gene sequence was provided as input query.
Protein ligand interaction
To analyze ligands interaction in FAS gene COACH server was used, which predicted top ligand interacting position in FAS gene. The ligand predicted was Zn with highest c-score and cluster size (Table). This provided more reliability for the selected variants C85, C119 and C127 in ECD of the gene.

### Predicted Ligand-Binding Sites

| C-Score | Cluster Size | Ligand Name | Consensus Binding Residues | rsID |
|:---:|:---:|:---|:---|:---|
| 0.10 | 6 | Zn | 82, 85, 101, 104 | rs2133502994 |
| 0.05 | 3 | CA | 91, 103, 104, 105, 124 | — |
| 0.05 | 3 | PTW | 307, 308, 311 | — |
| 0.05 | 3 | CZA | 254, 255, 257, 259, 262, 277, 280, 281 | — |
| 0.05 | 3 | ANP | 241, 242, 243, 244, 245, 246, 247 | — |

### TM-Site

| C-Score | Cluster Size | Ligand Name | Consensus Binding Residues | rsID |
|:---:|:---:|:---|:---|:---|
| 0.16 | 3 | CLA (1), CVM (1), PTW (1) | 307, 308, 311 | — |
| 0.13 | 2 | CVM (1), 1E2 (1) | 310, 314 | — |

### S-Site

| C-Score | Cluster Size | Ligand Name | Consensus Binding Residues | rsID |
|:---:|:---:|:---|:---|:---|
| 0.25 | 7 | ZN (6), SO4 (1) | 82, 85, 87, 88, 90, 101, 104, 119 | rs2133513826 |
| 0.16 | 3 | ZN (3) | 59, 63, 73, 82, 85, 101 | — |






References:


1. Sigrist, C. J., de Castro, E., Cerutti, L., Cuche, B. A., Hulo, N., Bridge, A.,…Xenarios, I. (2013). New and continuing developments at PROSITE. Nucleic Acids Res, 41, D344-347.
2. Wang, D., Liu, D., Yuchi, J., He, F., Jiang, Y., Cai, S.,…Xu, D. (2020). MusiteDeep: a deep-learning based webserver for protein post-translational modification site prediction and visualization. Nucleic Acids Res, 48(1), 140-146.
3. Warde-Farley, D., Donaldson, S. L., Comes, O., Zuberi, K., Badrawi, R., Chao, P.,…Morris, Q. (2010). The GeneMANIA prediction server: biological network integration for gene prioritization and predicting gene function. Nucleic Acids Res, 38(Web Server issue), 214-220.
4. Yang, M., Derbyshire, M. K., Yamashita, R. A., & Marchler‐Bauer, A. (2020). NCBI's conserved domain database and tools for protein domain analysis. Current protocols in bioinformatics, 69(1), e90.
5. Yang, J., Roy, A., & Zhang, Y. (2013). Protein–ligand binding site recognition using complementary binding-specific substructure comparison and sequence profile alignment. Bioinformatics, 29(20), 2588-2595.
6. Yariv, B., Yariv, E., Kessel, A., Masrati, G., Chorin, A. B., Martz, E.,…Ben‐Tal, N. (2023). Using evolutionary data to make sense of macromolecules with a “face‐lifted” ConSurf. Protein Science, 32(3), 4582.
