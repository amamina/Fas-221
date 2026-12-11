# Fas-221
Evaluation of potential mutations in FAS gene to understand their involvement in immuno-inflammatory disorder and cancer.
--------------------------------------------------------------------------------------------------------------------------------------------------

**MOTIVATION OF THE STUDY**:

Immune system dysregulation is a critical factor in the onset and progression of various severe pathologies. Dysfunctional lymphocytes can compromise immune responses, triggering excessive autoreactivity and leading to a spectrum of autoimmune diseases. Although immune-related diseases often arise from multifactorial etiologies, defects in the apoptotic pathway—particularly the extrinsic pathway—have been strongly implicated. 

The Fas and FasL signaling system are important for immune homeostasis, especially by regulating negative selection during the immune system’s development and ensuring deletion of autoreactive T cells. This mechanism contributes to central tolerance within thymus, and peripheral tolerance in rest of body. Furthermore this system helps to regulate the number of activated lymphocyte after pathogenic infections, removes autoreactive B cells, monitors the cytotoxic activity of NK cells and CD8 T cells, activates macrophages and regulates myeloid suppressor cells (Volpe et al., 2016). Fas/FasLG are members of Tumor necrosis factor (TNF) superfamily which is a large group of transmembrane proteins that play key roles in inflammation, cell proliferation, survival and cell death. Modulating their signaling pathways, either through stimulation or inhibition. They holds therapeutic potential for treating infections, autoimmune diseases and cancer (Vanamee & Faustman, 2018). 

Heterozygous mutations in FAS gene cause autoimmune lymphoproliferative syndrome (ALPS) in which patients develop nonmalignant lymphadenopathy and splenomegaly and exhibit higher CD4 and CD8 negative or double negative T-cells receptors (Price et al., 2014). Mutations causing FAS promotor polymorphism seem to contribute as risk factors for developing various clinical manifestations such as SLE, multiple sclerosis, rheumatoid arthritis, Hashimoto thyroiditis.[Check file 02_about FAS.md]

Among all gene mutations, single nucleotide variants (SNVs) are the most basic and frequent polymorphisms in human, making up 90% of all genomic polymorphisms. SNPs can occur in both exonic and intronic regions of genes, if they occur in coding regions, they are referred as nonsynonymous SNPs (nsSNPs). These variants alter amino acids and effect gene products, resulting in altered phenotypes (Dabhi & Mistry, 2014). Within nsSNPs, missense variants are the most widely studied due to their direct effect on protein function and because various in silico tools can predict their deleterious effects.

<div align="center">
  <img src="https://github.com/amamina/Fas-221/blob/main/Results/Figures/Abundance%20of%20SNVs.png" width="350">
</div>

**OBJECTIVES**:


The objective of this research is to analyze the mutational landscape of FAS gene and its ligand in immune inflammatory disorder. The analysis was conducted using various computational approaches and a range of in silico tools. This was achieved by following steps:
1. Identification of potential mutations associated with immune related diseases through a detailed review of literature.
2.  SNP data collection for FAS and FASLG.
3.  Prediction of potential pathogenic missense variants using 12 in silico tools.
4.  Analysis of reported pathogenic mutations in ClinVar.
5.  Computational analysis of conserved regions, structural alterations, diseases associations, and post translational modifications.
6.  Evaluation of variants causing disulfide bond loss and glycosylation loss.
7.  Prediction of 3D models for the receptor in both wild type and mutant variants.
8.  Providing a foundation for future experimental validation of the selected variants in FAS and FASLG genes and their role in progression of immuno-inflammatory disorder.**



**METHODOLOGY**:



The genomic data for this study was gathered from reliable biomedical and genomic dataset repositories, including Ensembl genome browser, UniProt, COSMIC, and National Center for Biotechnology Information (NCBI).
The protein coding transcript “FAS-221” (transcript ID: ENST00000652046.1) was selected. This transcript comprises 9 coding exons, with a transcription length of 3696 bps and a translational length of 335 amino acid residues. Among the 61 reported transcripts for FAS gene, it was the only transcript flagged by MANE Select along with 4 additional tags, with an annotation score of 5/5 in UniProt under identifier P25445-1. Its CCDS ID is CCDS7393 and RefSeq match is NM_000043.6.

nsSNPs data for FAS gene and its ligand was assessed through variants pathogenicity prediction from Ensembl genome browser, which catalog all possible variants and provide pathogenicity scores for missense variants through six primary tools: SIFT (v6.2.1), PolyPhen (v2.2.3), CADD (v1.7), REVEL, MetaLR (dbNSFP v4.7c) and MutationAssessor (dbNSFP v4.7c). These tools assign scores to determine whether each variant is likely to be benign or deleterious. To add an additional layer of reliability, six further tools: Align GVGD, PROVEAN, CADD, PANTHER, PhD-SNP, SNP&GO and P-Mut were employed in the analysis. This combined approach of 12 in silico tools allowed a comprehensive assessment of pathogenicity.

Missense mutations disturb protein stability and flexibility. Each substitution affects free energy of protein residues in both unfolded and folded confirmations (Studer et al., 2013). Mutations that cause decreased stability lead to misfolded protein and loss of its native structure. To check potential variants of FAS protein, MUpro (Cheng et al., 2006) and I-Mutant2.0 (Capriotti et al., 2005) tools were used. They work on SVM and neural network based approaches, and predict the value and direction of energy change (ΔΔG) by using sequences based information solely.

Single amino acid polymorphism manifest a wide range of structure to function alterations, including disruption of binding sites, structural stability loss and excision of PTM sites. To evaluate such lethal effects of selected variants we used MutPred-2 server. Its algorithm works on ML based method to calculate the pathogenicity of substitutions and provides probability score that ranges from 0 to 1. Value above 0.5 is considered deleterious and ˃0.75 depicts most deleterious phenotypic outcomes (Pejaver et al., 2020).

ConSurf is a web based tool that calculates the probabilistic evolutionary rate per site in the MSA by considering homologues phylogenetic relationship. These homologues are retrieved through hidden Markov model search tool (Yariv et al., 2023). Through NCBI Conserved Domain Database we observed FAS gene death domain and ligand binding domain to analyze conserved positions in the sequence. Potential variants positions were further analyzed to determine if they are involved in post translational modifications (PTMs). For this purpose we used MusiteDeep. It is a web based server that works on deep learning models to predict and visualize PTM sites in proteins (Wang et al., 2020). PROSITE (Sigrist et al., 2013) tool was used to analyze the FAS and FSALG families, domains and other functional sites. It provides analysis results by integrating ProRule, which is a collection of rules that enhance the prediction power by suggesting functionally critical amino acids (Sigrist et al., 2005).

For Protein-Protein interaction analysis was performed using GeneMANIA and for protein ligand interaction analysis was performed on COACH web server that make predictions by two methods, structure based algorithm (TM-SITE) and sequence specific alignment (S-SITE) (Yang et al., 2013). 

SWISS-MODEL works on homology modeling to predict mutant structures of proteins (Waterhouse et al., 2018). Template selection was based on high sequence identity and GMQE value, and the model having highest GMQE was selected for further interpretations. Validation of the built mutant models was performed by PROCHECK and ERRAT. PROCHECK generates a 3D profile, which is compared to amino acid sequence of the protein, In a correct model, most residues will show high score. It provides Ramachandran plots where a core value of amino acid residues equal to or above 0.9 is considered an indicative of good quality model (Lüthy et al., 1992), whereas ERRAT score above 90% suggests a high quality model particularly for those models derived from homology modeling (Colovos & Yeates, 1993). UCSF Chimera was used for visual analysis of FAS and FASLG gene and their molecular structures.

**RESULTS**:
A total of 11,386 variants were identified, including 392 missense variants, 35 frameshift variants, 31 splice acceptor variants, 37 splice donor variant, 149 synonymous variants, 16 stop-gained, 2 stop lost variants, and a large number of low impact variants [ Check Results/plots/Total variants of FAS reported in Ensembl.png]. All the 392 missense variants were subjected to pathogenicity analysis using 12 in silico tools to predict their functional impact on the gene  


<div align="center">
  <img src="https://github.com/amamina/Fas-221/blob/main/Results/plots/percentage%20pathogenicityacross%20tools.png" width="300">
</div>




Mutational landscape of FAS gene
A comprehensive mutational landscape of the FAS gene was designed to explicate the positions and significance of variants. Its construction was based on the reults of 12 pathogenicity prediction tools, followed by consensus-based selection of most deleterius variants from a total of 392 variants. Additionally 62 pathogenic variants reported in ClinVar database were included to encourge further analysis of gene by visulizing mutation positions in the protein, the corresponding exon encoding them and mapping the mutations above the transcript (Figure 4.4).
The landscape revealed the notable mutation hotspots ranging from frameshifts to missense variants. It directed that a particular variant is present in which domain of the transcript, and that domain is encoded by which exon, and that exon is composed of how many base pairs. This detailed view of variant location reveled that how these mutations affect or could affect protein functions, guiding us towards a more logical approach for further variants screening.

<div align="center">
  <img src="https://github.com/amamina/Fas-221/blob/main/Results/Figures/FAS%20mutaions.png" width="600">
</div>




**DISCUSSION**:

References:

Capriotti, E., Fariselli, P., & Casadio, R. (2005). I-Mutant2.0: predicting stability changes upon mutation from the protein sequence or structure. Nucleic Acids Res, 33, 306-310. https://doi.org/10.1093/nar/gki375


Cheng, J., Randall, A., & Baldi, P. (2006). Prediction of protein stability changes for single‐site mutations using support vector machines. Proteins: Structure, Function, and Bioinformatics, 62(4), 1125-1132.

Price, S., Shaw, P. A., Seitz, A., Joshi, G., Davis, J., Niemela, J. E.,…Rosenberg, P. S. (2014). Natural history of autoimmune lymphoproliferative syndrome associated with FAS gene mutations. Blood, 123(13), 1989-1999.

Pejaver, V., Urresti, J., Lugo-Martinez, J., Pagel, K. A., Lin, G. N., Nam, H.-J.,…Iakoucheva, L. M. (2020). Inferring the molecular and phenotypic impact of amino acid variants with MutPred2. Nature communications, 11(1), 5918.

Studer, R. A., Dessailly, B. H., & Orengo, C. A. (2013). Residue mutations and their impact on protein structure and function: detecting beneficial and pathogenic changes. Biochemical journal, 449(3), 581-594.



1. Volpe, E., Sambucci, M., Battistini, L., & Borsellino, G. (2016). Fas–fas ligand: Checkpoint of t cell functions in multiple sclerosis. Frontiers in immunology, 7, 382.

2. Vanamee, É. S., & Faustman, D. L. (2018). Structural principles of tumor necrosis factor superfamily signaling. Science signaling, 11(511), 4910.

Waterhouse, A., Bertoni, M., Bienert, S., Studer, G., Tauriello, G., Gumienny, R.,…Schwede, T. (2018). SWISS-MODEL: homology modelling of protein
structures and complexes. Nucleic Acids Res, 46(1), 296-303.

Yariv, B., Yariv, E., Kessel, A., Masrati, G., Chorin, A. B., Martz, E.,…Ben‐Tal, N. (2023). Using evolutionary data to make sense of macromolecules with a “face‐lifted” ConSurf. Protein Science, 32(3), 4582.

Lüthy, R., Bowie, J. U., & Eisenberg, D. (1992). Assessment of protein models with three-dimensional profiles. Nature, 356(6364), 83-85.

Colovos, C., & Yeates, T. O. (1993). Verification of protein structures: patterns of nonbonded atomic interactions. Protein Sci, 2(9), 1511-1519.

**Researcher**
Original reserach work of author Amina Ayub.
