# Summary Statistics

## Run-level metrics
## Amplicon-level metrics

* Mapped Reads 
* Bases with q>20, %
* Mb
* Median Read Length

# Individual runs
* PID - Patient ID
* Date - *Sample* Date
* Gene - Reference Gene (Region of HIV genome)
* Compartment - Source compartment for sample - TODO : We need a mapping from abbreviations to label
* Region - Maximal contiguous region bracketed by positions with at least %d covering reads (Defaults to 500)
* Coverage - Median per base coverage
* Reads (clones) - Total Mapped Reads (% unique, i.e. is not a exact match to another read)
* Diversity, % - Mean pairwise nucleotide diversity
* S, % - Mean pairwise synonymous diversity (per nucleotide site)
* NS, % - Mean pairwise non-synonymous diversity (per nucleotide site)
* X4, % - Percent of reads predicted to be X4- or dual- tropic (IDEPI, env only)

# Intra-host Evolution
* PID - Patient ID
* Gene - Reference Gene (Region of HIV genome)
* Compartment - Source compartment for sample - TODO : We need a mapping from abbreviations to label
* Sample date - *Sample* Date
* Diversity, % - Mean pairwise nucleotide diversity - (expected substitutions per codon)
* Syn diversity, % - Mean pairwise synonymous diversity (per nucleotide site) - (expected substitutions per codon)
* Non-syn diversity, % - Mean pairwise non-synonymous diversity (per nucleotide site) - (expected substitutions per codon)
* TN93 diversity, % - `total_diversity` calculated from intra_host.bf. (expected substitutions per codon)
* Divergence, % - Computes divergence based on [this function](https://github.com/veg/hyphy/blob/b2b9c03905c18226ed63c9da1bc49d819f5609e7/res/TemplateBatchFiles/Utility/TreeFunctions.bf#L3). Assuming that it is the mean fraction of nucleotide sites that differ between pairs of individuals.
* Syn divergence, % - Same as divergence, but with a call to BRANCH_LENGTH_STENCIL["Syn"] prior, which compute branch lengths based only on "Syn" substitutions.
* Non-syn divergence, % - Same as divergence, but with a call to BRANCH_LENGTH_STENCIL["NonSyn"] prior, compute branch lengths based only on "NonSyn" substitutions.
* TN93 divergence, % - 
* Mean length, aa - Mean sequence length (after aa translation)
