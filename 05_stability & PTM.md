Missense mutations disturb protein stability and flexibility. Each substitution affects free energy of protein residues in both unfolded and folded confirmations (Studer et al., 2013). Mutations that cause decreased stability lead to misfolded protein and loss of its native structure. They have been found associated with certain genetic diseases and cancer. To check potential variants of FAS and FASLG protein, MUpro (Cheng et al., 2006) and I-Mutant2.0 (Capriotti et al., 2005) tools were used. They work on SVM and neural network based approaches, and predict the value and direction of energy change (ΔΔG) by using sequences based information solely.
The value of energy change suggests impact of missense variant on protein function. The input was plain FAS and FASLG sequence along with the mutation position and the wild type and mutated amino acid. These tools allow the prediction of single substitution at a time.
SAPs manifest a wide range of structure to function alterations, including disruption of binding sites, structural stability loss and excision of PTM sites. To evaluate such lethal effects of selected variants we used MutPred-2 server. Its algorithm works on ML based method to calculate the pathogenicity of substitutions and provides probability score that ranges from 0 to 1. Value above 0.5 is considered deleterious and ˃0.75 depicts most deleterious phenotypic outcomes (Pejaver et al., 2020). The input was FASTA format sequence of FAS-221 and FASLG-202 with list of substitutions.

To further analyze the variants selected after consensus based approach MutPred2 server was used. This platform provided an in depth understanding of the structural alterations that could occur upon the substitution of single amino acid in FAS gene. A total of 30 variants were reported with a high pathogenic score >0.45 (Table). Stability changes in the variants were analyzed using MUpro and I-Mutant. MUpro identified 82 variants with decreased stability, while I-Mutant showed 71 variants with decreased stability and 12 with increased stability but with low RI. A comprehensive approach was applied to screen potential variants based on results of structure alterations and stability analysis.





<div align="center">
  <img src="https://github.com/amamina/Fas-221/blob/main/Results/tables/structural%20alterations_01.png" width="900">
</div>

<div align="center">
  <img src="https://github.com/amamina/Fas-221/blob/main/Results/tables/structural%20alterations_02.png" width="900">
</div>

<div align="center">
  <img src="https://github.com/amamina/Fas-221/blob/main/Results/tables/structural%20alteration_03.png" width="900">
</div>

<div align="center">
  <img src="https://github.com/amamina/Fas-221/blob/main/Results/tables/structural%20alteration_04.png" width="900">
</div>




References:




1. Capriotti, E., Fariselli, P., & Casadio, R. (2005). I-Mutant2.0: predicting stability changes upon mutation from the protein sequence or structure. Nucleic Acids Res, 33, 306-310.
2. Cheng, J., Randall, A., & Baldi, P. (2006). Prediction of protein stability changes for single‐site mutations using support vector machines. Proteins: Structure, Function, and Bioinformatics, 62(4), 1125-1132.
3. Pejaver, V., Urresti, J., Lugo-Martinez, J., Pagel, K. A., Lin, G. N., Nam, H.-J.,…Iakoucheva, L. M. (2020). Inferring the molecular and phenotypic impact of amino acid variants with MutPred2. Nature communications, 11(1), 5918.
4. Studer, R. A., Dessailly, B. H., & Orengo, C. A. (2013). Residue mutations and their impact on protein structure and function: detecting beneficial and pathogenic changes. Biochemical journal, 449(3), 581-594.
