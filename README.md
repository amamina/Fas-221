[![RJAHS](https://img.shields.io/badge/RJAHS-Published%20Article-1F4E79?style=flat-square)](https://journals.riphah.edu.pk/index.php/rjahs/article/view/2871)

# Fas-221
[![Publication](https://img.shields.io/badge/Publication-Read%20Article-blue?style=for-the-badge&logo=readthedocs)](https://journals.riphah.edu.pk/index.php/rjahs/article/view/2871)

[![Journal](https://img.shields.io/badge/Journal-RJAHS-blue?style=flat-square)](https://journals.riphah.edu.pk/index.php/rjahs/article/view/2871)
[![Publication](https://img.shields.io/badge/Status-Published-success?style=flat-square)](https://journals.riphah.edu.pk/index.php/rjahs/article/view/2871)
[![Article](https://img.shields.io/badge/Research-In%20Silico-purple?style=flat-square)](https://journals.riphah.edu.pk/index.php/rjahs/article/view/2871)



--------------------------------------------------------------------------------------------------------------------------------------------------
Evaluation of potential mutations in FAS gene to understand their involvement in immuno-inflammatory disorder and cancer.
--------------------------------------------------------------------------------------------------------------------------------------------------

**MOTIVATION OF THE STUDY**:

Immune system dysregulation is a critical factor in the onset and progression of various severe pathologies. Dysfunctional lymphocytes can compromise immune responses, triggering excessive autoreactivity and leading to a spectrum of autoimmune diseases. Although immune-related diseases often arise from multifactorial etiologies, defects in the apoptotic pathway—particularly the extrinsic pathway—have been strongly implicated. 

The Fas and FasL signaling system are important for immune homeostasis, especially by regulating negative selection during the immune system’s development and ensuring deletion of autoreactive T cells. This mechanism contributes to central tolerance within thymus, and peripheral tolerance in rest of body. Furthermore this system helps to regulate the number of activated lymphocyte after pathogenic infections, removes autoreactive B cells, monitors the cytotoxic activity of NK cells and CD8 T cells, activates macrophages and regulates myeloid suppressor cells (Volpe et al., 2016). Fas/FasLG are members of Tumor necrosis factor (TNF) superfamily which is a large group of transmembrane proteins that play key roles in inflammation, cell proliferation, survival and cell death. Modulating their signaling pathways, either through stimulation or inhibition. They holds therapeutic potential for treating infections, autoimmune diseases and cancer (Vanamee & Faustman, 2018). 

Heterozygous mutations in FAS gene cause autoimmune lymphoproliferative syndrome (ALPS) in which patients develop nonmalignant lymphadenopathy and splenomegaly and exhibit higher CD4 and CD8 negative or double negative T-cells receptors (Price et al., 2014). Mutations causing FAS promotor polymorphism seem to contribute as risk factors for developing various clinical manifestations such as SLE, multiple sclerosis, rheumatoid arthritis, Hashimoto thyroiditis.[Check file: https://github.com/amamina/Fas-221/blob/main/02_about%20FAS.md]

Among all gene mutations, single nucleotide variants (SNVs) are the most basic and frequent polymorphisms in human, making up 90% of all genomic polymorphisms. SNPs can occur in both exonic and intronic regions of genes, if they occur in coding regions, they are referred as nonsynonymous SNPs (nsSNPs). These variants alter amino acids and effect gene products, resulting in altered phenotypes (Dabhi & Mistry, 2014). Within nsSNPs, missense variants are the most widely studied due to their direct effect on protein function and because various in silico tools can predict their deleterious effects.

<div align="center">
  <img src="https://github.com/amamina/Fas-221/blob/main/Results/Figures/Abundance%20of%20SNVs.png" width="350">
<br>
  <b>Abundance of SNVs in genome
(Adapted from Ensembl Genome Browser v.113)</b>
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


<div align="center">
  <img src="https://github.com/amamina/Fas-221/blob/main/Results/Figures/flowsheet.png" width="600">
</div>




**RESULTS**:




A total of 11,386 variants were identified, including 392 missense variants, 35 frameshift variants, 31 splice acceptor variants, 37 splice donor variant, 149 synonymous variants, 16 stop-gained, 2 stop lost variants, and a large number of low impact variants [Check Results/plots/Total variants of FAS reported in Ensembl: https://github.com/amamina/Fas-221/blob/main/Results/plots/Total%20variants%20of%20FAS%20reported%20in%20Ensembl.png]. 
All the 392 missense variants were subjected to pathogenicity analysis using 12 in silico tools to predict their functional impact on the gene  




<div align="center">
  <img src="https://github.com/amamina/Fas-221/blob/main/Results/plots/percentage%20pathogenicityacross%20tools.png" width="700">
</div>



<div align="center">
  <img src="https://github.com/amamina/Fas-221/blob/main/Results/tables/missense%20mutations_01.png" width="700">
</div>



For complete 392 missense mutations Check [Comprehensive in silico prediction of FAS gene missense mutations: https://github.com/amamina/Fas-221/blob/main/04_deleterious_nsSNPs.md]



A comprehensive mutational landscape of the FAS gene was designed to explicate the positions and significance of variants. Its construction was based on the reults of 12 pathogenicity prediction tools, followed by consensus-based selection of most deleterius variants from a total of 392 variants. Additionally 62 pathogenic variants reported in ClinVar database were included to encourge further analysis of gene by visulizing mutation positions in the protein, the corresponding exon encoding them and mapping the mutations above the transcript.
The landscape revealed the notable mutation hotspots ranging from frameshifts to missense variants. It directed that a particular variant is present in which domain of the transcript, and that domain is encoded by which exon, and that exon is composed of how many base pairs. This detailed view of variant location reveled that how these mutations affect or could affect protein functions, guiding us towards a more logical approach for further variants screening.

<div align="center">
  <img src="https://github.com/amamina/Fas-221/blob/main/Results/Figures/FAS%20mutaions.png" width="600">
<br>
  <b>Mutational landscape of FAS gene</b>
  <br>Image subject to copyright  © </b>
</div>


A consensus based approach was applied to selectively screen variants most likely to have significant pathogenic impact on protein function. This approach led to the selection of 83 potential variants in FAS gene. To further analyze the variants selected after consensus based approach MutPred2 server was used. A total of 30 variants were reported with a high pathogenic score >0.45. Stability changes in the variants were analyzed using MUpro and I-Mutant. MUpro identified 82 variants with decreased stability, while I-Mutant showed 71 variants with decreased stability and 12 with increased stability but with low RI. A comprehensive approach was applied to screen potential variants based on results of structure alterations and stability analysis.

Check [Results of MutPred2 analysis for structural alterations in FAS. MUpro and I-Mutant analysis for stability change https://github.com/amamina/Fas-221/blob/main/05_stability%20%26%20PTM.md]

Through stability analysis and Mutpred2 ( >0.45) predictions, a total of 48 variants were selected, excluding those with score below the threshold as well as variants located in the signal peptide region (1-25 amino acid residues). The positions of these variants were analyzed by using ConSurf server. The results predicted that these variants were located at 30 positions across the protein, all of which founded to be highly conserved. Among these 21 positions (C101, C119, C127, C85, C135, C140, C149, C157, C165, C59, C63, C73, F134, E114, G112, R250, E272, M240, D260, I259, V245) showed a score of 9 on conservation scale. Six positions (E116, T125, I262, Q276, I310, V275) had a score of 8. And 2 positions (L242, N132) scored 7 on conservation scale. These conserved positions were further analyzed to screen the most potentially deleterious substitutions among these 48 predicted. NCBI conserved domain analysis revealed that 19 of these 30 variants were located in the highly conserved domain cd10579 (ligand binding region) while the remaining variants were in the conserved death domain ; cd08316 (death domain) (Table 4.4). Position C59 was identified as conserved in the CRD1 region of FAS protein.

In the final selection among the six variants selected through PROSITE analysis, a total of three variants with posterior probabilities >0.5 for disulfide bond alteration were selected for mutant model predictions including C85Y (Pr. 0.43), C119Y (Pr. 0.52), C127G (Pr. 0.56).
Out of 392 missense variants in FAS were evaluated using 12 in silico tools, highlighting the variant follwoing three variants as most deleterious and predicted to disrupt disulfide bond formation, leading to structural instability and loss of function: 
1. C85Y (rs2133502994)
2.  C119Y (rs2133513826),
3.   C127G (rs1848386782)

For this purpose SWISS-MODEL was used to generate mutant models with best model quality estimation (GMQE) values. Template P25445.1A was selected for all three substitutions in FAS gene. All the models achieved a GMQE of 0.78 with 99.7% sequence identity. These models were further verified by ERRAT and PROCHECK. 3D visualization and distance calculations for the wild type and mutant protein models were performed using UCSF Chimera 1.18.

**In the wild type C85 model the disulfide bond distance was 2.03Å, while in the mutant model the bond was completely lost due to the substitution of an aromatic amino acid, tyrosine. In C119 wild type model, the SS bond distance was 2.01Å but was lost in the mutant model. Similarly in the C127 wild type model, the SS distance was 2.04Å, whereas mutant model showed a complete loss of SS bond (Figure).

**

<div align="center">
  <img src="https://github.com/amamina/Fas-221/blob/main/Results/Figures/disulfide%20bond.png" width="600">
<br>
  <b>SNPs structure analysis by UCSF chimera. (A) The wild type C85 protein (left) shows disulfide bond with C101, while the mutant Y85 (rs2133502994) (right) shows a loss of disulfide bond. (B) C119 wild type protein (left) shows disulfide bond with C104, while the mutant Y119 (rs2133513826) (right) shows a loss of disulfide bond. (C) The wild type C127 (left) shows disulfide bond with C107, while the mutant G127 (rs1848386782) (right) shows a loss of disulfide bond.</b>
</div>




**Conclusion**:




In the light of comprehensive computational analysis it can be concluded that mutations in cell death associated genes FAS and FASLG may contribute to immune-inflammatory disease. Potential missense mutations in conserved regions of their transcripts are pathogenic in nature and may play a role in immune cells proliferation and disease pathogenesis. Studies on FAS and FASLG mutations could provide a better understanding of immune system disorders and pave the way for targeted therapeutics to restore apoptotic homeostasis in immune cells.




**References**:



1. Capriotti, E., Fariselli, P., & Casadio, R. (2005). I-Mutant2.0: predicting stability changes upon mutation from the protein sequence or structure. Nucleic Acids Res, 33, 306-310.
2. Cheng, J., Randall, A., & Baldi, P. (2006). Prediction of protein stability changes for single‐site mutations using support vector machines. Proteins: Structure, Function, and Bioinformatics, 62(4), 1125-1132.
3. Colovos, C., & Yeates, T. O. (1993). Verification of protein structures: patterns of nonbonded atomic interactions. Protein Sci, 2(9), 1511-1519.
4. Lüthy, R., Bowie, J. U., & Eisenberg, D. (1992). Assessment of protein models with three-dimensional profiles. Nature, 356(6364), 83-85.
5. Pejaver, V., Urresti, J., Lugo-Martinez, J., Pagel, K. A., Lin, G. N., Nam, H.-J.,…Iakoucheva, L. M. (2020). Inferring the molecular and phenotypic impact of amino acid variants with MutPred2. Nature communications, 11(1), 5918.
6. Price, S., Shaw, P. A., Seitz, A., Joshi, G., Davis, J., Niemela, J. E.,…Rosenberg, P. S. (2014). Natural history of autoimmune lymphoproliferative syndrome associated with FAS gene mutations. Blood, 123(13), 1989-1999.
7. Studer, R. A., Dessailly, B. H., & Orengo, C. A. (2013). Residue mutations and their impact on protein structure and function: detecting beneficial and pathogenic changes. Biochemical journal, 449(3), 581-594.
8. Vanamee, É. S., & Faustman, D. L. (2018). Structural principles of tumor necrosis factor superfamily signaling. Science signaling, 11(511), 4910.
9. Volpe, E., Sambucci, M., Battistini, L., & Borsellino, G. (2016). Fas–fas ligand: Checkpoint of t cell functions in multiple sclerosis. Frontiers in immunology, 7, 382.
10. Waterhouse, A., Bertoni, M., Bienert, S., Studer, G., Tauriello, G., Gumienny, R.,…Schwede, T. (2018). SWISS-MODEL: homology modelling of protein structures and complexes. Nucleic Acids Res, 46(1), 296-303.
11. Yariv, B., Yariv, E., Kessel, A., Masrati, G., Chorin, A. B., Martz, E.,…Ben‐Tal, N. (2023). Using evolutionary data to make sense of macromolecules with a “face‐lifted” ConSurf. Protein Science, 32(3), 4582.



**Author**
Amina Ayub.
