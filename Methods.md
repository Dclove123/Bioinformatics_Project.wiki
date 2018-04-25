## Data Acquisition
For the Hidden Markov Model, the observed states were the domains (C and V) while the hidden states were the amino acid frequencies.

_(Insert HMM)_

Amino acid sequences were acquired in FASTA format from the IMGT/LIGM database where the search entries consisted of the C (constant) domain and the V (variable) domain _of the light chain_. These sequences came from the antibodies of humans and _Oncorhynchus mykiss_ (Rainbow trout), each of which had varying lengths. 

After the sequences were acquired, Python programs were created in order to:
- Appropriately format the obtained FASTA files to better read the sequences
- Determine the amino acid frequencies of each sequence
- Perform the Viterbi algorithm

The sequences were run through the Viterbi algorithm using a Python program to obtain the most-likely state sequences. However, this was done with the constraint that the light chain sequences all begin from the variable domain and that once the variable states switched to constant states, it will not revert back.

The sequences with C-domains listed in the database were used to create the experimental sequences for comparison to the Viterbi state sequences. This was done in order to test the accuracy of the algorithm.




