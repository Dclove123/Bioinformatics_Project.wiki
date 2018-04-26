## Immunoglobulins: L and V gene segments of the V-domain
Immunoglobulins (IG or antibodies) are proteins primarily used by the organism's immune system to target and bind to specific antigens of potential pathogens (such as bacteria and viruses).

The structure of an IG is Y-shaped and consists of two heavy and two light chains, classified and sectioned by their respective domains and regions. The regions of the IG include the _Fab_ region, which binds to the antigen; and the _Fc_ region, which is the base of the antibody that interacts with the other components of the immune system. The IG also has multiple domains, but the one in question is the variable (V) domain. This domain, like its name suggests, accounts for the specificity needed to recognize unique antigens. Within this domain there are up to 3 different regions: variable (V), joining (J) and diversity (D) regions. 

![Basic Antibody Structure](https://www.thermofisher.com/us/en/home/life-science/antibodies/antibodies-learning-center/antibodies-resource-library/antibody-methods/immunoglobulin-structure-classes/jcr:content/MainParsys/image_f4e4.img.320.high.png/1513618475502.png)

Each V gene segment is preceded at its 5’ end by a signal or leader (L) peptide that guides the heavy or light chain through the endoplasmic reticulum. This L peptide is cleaved from the nascent light and heavy chains before the assembly of the final Ig molecule. 

![Antibody Structure](https://github.com/Dclove123/Bioinformatics_Project/blob/master/Scripts/Output/tmp4B108.jpg)

## Hidden Markov Models
Markov models provide a systematic view of dynamic systems with inter-transitional states. These states can be analyzed to best determine their transitional probabilities. With a basic Markov model, the only parameters in a given system that are directly analyzable are the observed states.

A Hidden Markov Model (HMM) however illustrates a dynamic system of both observed and _hidden_ states. It is a commonly used statistical model in biology that helps illustrate how observed states may be influenced by the hidden states of the system. With HMMs, the hidden states determine the occurrence (or emission) probability of the system's observed states. Thus, transitional and emission probabilities can be obtained from the observed states.

### Viterbi Algorithm
The Viterbi Algorithm is a type of dynamic programming algorithm used to recursively determine the most likely sequence of hidden states that would give the observed events. It is often used with Hidden Markov Models.
 
From the Viterbi Algorithm, a path matrix is created in order to determine the best scoring through a single path across each state. This is how the most likely sequence of hidden states is generated. Each entry into the matrix attempts to maximize the previous score, then transition from the previous state to the current state. Upon transitioning, the previous score is multiplied by the emission probability for the current state.
 
Once the path matrix is constructed, a single path can be followed across each hidden state, following the largest score (which may alternate between observed states). The state sequence is generated from this matrix path.

 

By using Hidden Markov Models and Viterbi algorithms to analyze a given system of hidden and observed states, we are able to obtain:
- A transition probability matrix
- An emission probability matrix
- A path matrix that illustrates the likely hidden state sequence

