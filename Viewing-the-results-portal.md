# Summary Statistics

## Run-level metrics

Metrics for the entire run (All items in the directory).  

* Mapped Reads - Reads successfully mapped to the reference genome
* Bases with q>20, % - percentage of bases with a quality score above 20
* Mb - total bases in the run. 
* Median Read Length - Median sequence read length

## Amplicon-level metrics

Currently unsure how this is assessed. 

* Mapped Reads - Reads successfully mapped to the reference genome
* Bases with q>20, % - percentage of bases with a quality score above 20
* Median Read Length - Median sequence read length
* Clusters - Number of clusters per amplicon, see Key Terms.
* Reads/cluster - Self-explanatory
* Coverage per aminoacid - taken from `prot-coverage.json`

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
* Divergence, % - Computes divergence based on [this function](https://github.com/veg/hyphy/blob/b2b9c03905c18226ed63c9da1bc49d819f5609e7/res/TemplateBatchFiles/Utility/TreeFunctions.bf#L3). Assuming that it is the mean fraction of nucleotide sites that differ between pairs of individuals.
* Syn divergence, % - Same as divergence, but with a call to `BRANCH_LENGTH_STENCIL["Syn"]` prior, which compute branch lengths based only on "Syn" substitutions.
* Non-syn divergence, % - Same as divergence, but with a call to `BRANCH_LENGTH_STENCIL["NonSyn"]` prior, compute branch lengths based only on "NonSyn" substitutions.
* TN93 divergence, % - 
* Mean length, aa - Mean sequence length (after aa translation)

# Key Terms
* Diversity - expected substitutions per codon
* Divergence - mean distance from a chronic infection sequence to the MRCA. Used for the assessment of intrasubtype HIV-1 dual infection. 
    * According to [this paper](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3011997/) 
    > Divergence thresholds were set at 2% for RT and p24 and 5% for C2-V3. A sample was further evaluated for dual infection if the divergence of at least one of its coding regions exceeded the threshold and if the phylogenetic structure of at least one sliding window in that region indicated dual infection (i.e., two viral subpopulations separated by a branch with high bootstrap support).
* Cluster - Because the median read length is >50% of the length of sequenced amplicons, we performe simple clustering of error-corrected reads, where two reads are merged in the same cluster if 
    1. They do not differ except in positions where one of the sequences had an error-induced *indel*.
    2. They match at X or more nucleotide positions, where X is the maximum of 100 or half of the median read length. 
	
    > Condition (ii.) allows clusters to absorb shorter reads that match the longer sequences exactly. Each cluster is represented by its consensus sequence, and by the number of reads assigned to the cluster. Note that by construction each read in the cluster matches the consensus sequence in all positions where the read has resolved bases, so the pairwise distance between any two reads in the same cluster is 0 as defined in the next step. 
