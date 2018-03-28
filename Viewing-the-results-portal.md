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
* Diversity, % - Mean pairwise nucleotide diversity
* Syn diversity, % - Mean pairwise synonymous diversity (per nucleotide site)
* Non-syn diversity, % - Mean pairwise non-synonymous diversity (per nucleotide site)
* TN93 diversity, % - `total_diversity` calculated from intra_host.bf. 
* Divergence, % - 
* Syn divergence, % - 
* Non-syn divergence, % - 
* TN93 divergence, % - 
* Mean length, aa - 
