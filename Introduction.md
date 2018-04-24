## Immunoglobulins: C-domains and V-domains
Immunoglobulins (IG or antibodies) are proteins primarily used by the organism's immune system to target and bind to specific antigens of potential pathogens (such as bacteria and viruses).

The structure of an IG is Y-shaped and consists of two heavy chains and two light chains, classified and sectioned by domains and regions. The regions of the IG include the _Fab_ region, which binds to the antigen; and the _Fc_ region, which is the base of the antibody that interacts with the other components of the immune system. The IG also has multiple domains, but the main ones of concern are the constant (C) domains and the variable (V) domains. The C-domains retain an amino acid sequence that is fairly conserved across different species. The V-domains, however, contain an amino acid sequence that varies and is what accounts for the antibodies' specificity for recognizing unique antigens. Both regions contain C-domains and the heavy chain while the _Fab_ region is where the V-domains and light chain are found.

![Basic Antibody Structure](https://www.thermofisher.com/us/en/home/life-science/antibodies/antibodies-learning-center/antibodies-resource-library/antibody-methods/immunoglobulin-structure-classes/jcr:content/MainParsys/image_f4e4.img.320.high.png/1513618475502.png)

## Hidden Markov Models
Markov models provide a systematic view of dynamic systems with inter-transitional states. These states and can be analyzed to best determine their transitional probabilities. With a simple, basic Markov model, the only parameters of a given system that we're able to directly analyze are the visible, observed states.

A Hidden Markov Model (HMM) however illustrates a dynamic system of both observed and _hidden_ states. It is a commonly used statistical model in biology and helps illustrate how these observed states may be specifically influenced by the hidden states in a given system. With HMMs, the hidden states determine the occurrence (or emission) of the system's observed states. Thus, transitional and emission probabilities can be obtained for the observed states.

### Viterbi Algorithm
The Viterbi Algorithm is a type of dynamic programming algorithm used to determine the most likely sequence of hidden states that would give the observed events. It is often used with Hidden Markov Models.

By using the Hidden Markov Model and the Viterbi algorithm to analyze a given system of observed and hidden states, we are able to obtain:
- A transition probability matrix
- An emission probability matrix
- A path matrix that illustrates the likely hidden state sequence

