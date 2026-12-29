# protein simulation + notes

- Working Colab notebook for 3D coarse-grained protein modeling using an elastic network model, where harmonic springs between nearby residues preserve the native fold to show local fluctuations rather than folding or unfolding pathways.
- Unit-handling and topology bugs in the 2025 notebook broke multi-chain structure. MDTraj coordinates in nm were read as Å, compressing the model and creating spurious cross-chain bonds (up to 15.6 Å vs. ~3.8 Å for a real Cα–Cα spacing). 
- Added a diagnostic cell plotting temperature, RMSD, and per-residue motion to separate genuine thermal breathing from unit/connectivity artifacts before interpreting trajectories.
- Because ENMs only restrain native contacts, they cannot test global topological rearrangements; for further background on folding mechanics and more interesting facts (only ~1% of PDB structures form mathematical knots, and with only five identified knot types!) see my article, [An Introduction to Protein Folding](https://www.utsc.utoronto.ca/ctl/sites/utsc.utoronto.ca.ctl/files/docs/resource-files/U_t__Mathazine_Summer_2025%20%2812%29_1.pdf), in *U(t)-Mathazine*.
