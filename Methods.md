## Data Acquisition
For the Hidden Markov Model, the observed states are the Leading (L) and Variable (V) gene segments while the hidden states are the calculated amino acid frequencies. 

![Antibody HMM](https://github.com/Dclove123/Bioinformatics_Project/blob/master/Data/BCH339N%20HMM(1).PNG)

Amino acid sequences of various lengths were acquired in FASTA format from the IMGT/LIGM database. These L and V gene segments encode part of the V region of antibodies in humans and _Oncorhynchus mykiss_ (Rainbow trout).

After the sequences were acquired, Python programs were created in order to:
- Appropriately format the obtained FASTA files to better read the sequences
- Determine the amino acid frequencies of each sequence
- Perform the Viterbi algorithm

The sequences were run through the Viterbi algorithm to obtain the most-likely state sequences. However, this was done with the constraint that gene segments will begin with a leading gene segment and transition to the v gene segment, without reverting back.

The LV gene sequences listed in the database were used to create experimental sequences for comparison to the Viterbi result states. This was done in order to test the accuracy of the algorithm.




