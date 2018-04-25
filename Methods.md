## Data Acquisition
Using the database IMGT and light chain sequences were extracted. In addition, C-chain sequences and V-domain sequences were pulled to create amino acid frequencies. The frequencies would be used as the hidden states of the HMM.

A Viterbi algorithm was built from scratch with the constraints that the light chain sequences all start in the Variable-domain section and once there is a switch from variable to constant it will not revert back.

Extracted full light chain sequences were run through algorithm and recorded. 

Predicted sequences were compared to experimental sequences and the accuracy of the algorithm was calculated. Manually, sequences that in the IMGT database had their C-domains listed were then used to create the experimental sequences that were used to compare.