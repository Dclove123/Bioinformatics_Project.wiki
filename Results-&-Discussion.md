# Results


## Output Data Files

[Amino Acid Frequencies of L-region](https://github.com/Dclove123/Bioinformatics_Project/blob/master/Scripts/Output/DatabaseLOut.txt)

[Amino Acid Frequencies of V-region](https://github.com/Dclove123/Bioinformatics_Project/blob/master/Scripts/Output/DatabaseVOut.txt)

[Plot of errors](https://github.com/Dclove123/Bioinformatics_Project/blob/master/Scripts/Output/viterbiPlot.xlsx)

[Final Aligned Output](https://github.com/Dclove123/Bioinformatics_Project/blob/master/Scripts/Output/LVSeqOutAnalysis.txt)

Text version of the experimental state sequences, viterbi calculated state sequences and error.

[[https://github.com/Dclove123/Bioinformatics_Project/blob/master/Scripts/Output/Viterbigraph.PNG]]
**Figure 1.** The error rate of the viterbi algorithm in bins of one-tenth the range

# Discussion
The purpose of the analysis was to create a functional and accurate viterbi algorithm using a Hidden Markov Model. Comparing the results of the viterbi algorithm with experimentally determined L-peptide sequences, the viterbi algorithm was able to predict the change in state with 98.1% of the sequences having an error of less than ~10%. Given this analysis we have shown that we are able to predict the transition between L- and V-regions with high accuracy which can be applied to potentially determining other regions of antibodies.