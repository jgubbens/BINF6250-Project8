# Option A: Profile hidden Markov models

# Introduction
For this project, we will extend the given `HMM.py` file to buile a Profile HMM. A Prfile HMM is designed to take in a multiple sequence alignment to capture specific protein position-specific patterns. From the multiple sequence alignment, we will be able to identify which sequences are conserved, which allow substitutions, and where idels (insertions or delitions) usually occur. 

# Algorithm Design
A profile HMM is designed to take into account a specific motif. Each column will have three state options according to how the sequence lines up with the motif.
- **Match:** state M(i). Emission from this state will be the currect states amino acid residue. In this case, a match does *not* mean the residues have to match, but rather there is not an insertion or deletion at this position.

    *Note: We will always end on a match state*

- **Insertion:** state I(i). Emission from this state will the the residue that is inserted. It will reflect extra amino acid residues found in the sequence compared to the motif sequence between positions `i` and `i+1`.
- **Deletion:** state D(i). There is *no* emission from a deletion state, and position `i` in the sequence will be skipped.

![Alt text](images/states_overview.png)
(Durand et al, 2019)

# Steps
**1. Training alignment**

Multiple homologous sequences are aligned. Determine the consensus length, which will be the number of conserved columns (or number of Match states). In the example below, the consensus length is 3 because that is how many columns there could be a match state in.

![Alt text](images/step1.png)


**2. Assign states to columns**

For each column, we determine whether we will have a match or insertion state. We compare percentages of gaps at each position: if it is <= 50% it will be a match, if it >50% it will be a gap. For example, at position 1 over all the sequences, the possible residues are: V,V,V,I (shown below) which will give us a percentage of 0%, meaning it will be catagorized as a match state. But in position 3, the possible residues are: -,-,-,A giving us a percentage of 75%, menaing that will be an insertion state.

![Alt text](images/step2.png)


**3. Label each sequence**

Label each position accodring the staes previously assigned. For example, the original sequence `VG--H` would be labeled as: V(M1) G(M2) H(M3).

Deletions are labeled once. For example, the second sequence `V---N` would be labeled as: V(M1) -(D2) N(M3)

The third sequence `VE--D` would be labeled similarly: V(M1) E(M2) D(M3)

Insertions are labeled each time they appear. The final sequence `IAAND` would be labeled as: I(M1) A(M2) A(I2) D(I2) N(M3)


**4. Calculate Emission probabilities for Match states**

We count residue frequencies at each position and divide by the total number of sequences to determine probabilities of different residues at each match position. Make sure to apply a pseudocount here to avoid any zero probabilities (anything we didn't see in training but could see in testing).


**5. Compute Insertion state emissions**

Insertions states will use background distribution (not specific positions). All amino acid residues across all sequences are counted, and divided by the total number of amino acid residues found in total to determine overall probability of seeing them in the sequence, disregarding the position they are seen at. A psuedocount is added here as well to avoid zero probabilties.


**6. Compute Transition state emissions**

Count all transitions from each states in the labeled sequence, and then normalize by dividing by number of sequences. We will add a pseudocount here as well. 

Example for M(1): 


![Alt text](images/step6.png)

Total number transitions = 3, total number sequences = 4

Contiune this scoring for the rest of the states. 


**7. Complete parameter table for emission states**

Fill a table with top emissions for each state. This will allow us to score new sequences or continue with further training of the pHMM.




# Pseudocode
Put pseudocode in this box:

```
Some pseudocode here
```

# Successes
Description of the team's learning points

# Struggles
Description of the stumbling blocks the team experienced

# Personal Reflections
## Group Leader
Group leader's reflection on the project

## Other member
Other members' reflections on the project

# Generative AI Appendix
As per the syllabus
