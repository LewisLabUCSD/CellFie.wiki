We propose two approaches to describe the scheme of threshold imposition on expression value for gene and/or reaction to be considered as “active”.

- **Global approach**, the threshold value is the same for all the genes. The global approach is mainly applied when only one sample is available (i.e. sample could be associated with a condition, a cell-type or a tissue) and/or no information is available in the literature to define expression threshold for a single gene. The user can define the global threshold using a value or a percentile
    
     • **value** - the user provides the gene expression value for which a gene will be considered as active;

     • **percentile** - the threshold value will be defined based on a percentile (defined by the user) of the distribution of expression value for all the genes and across all samples of the user dataset
- **Local approach**, the threshold value is different for all the genes. The local approach is often applied when multiple samples are available as it allows having a relative assessment of the activity of a gene across samples. Multiple options are available to compute the local thresholds:
    
     • **Mean** - the threshold for a gene is defined as the mean expression value of this gene across all the samples, tissues, or conditions (option only available if more than 3 samples are provided by the user).

     • **MinMaxMean** - the threshold for a gene is determined by the mean of expression values observed for that gene among all the samples, tissues, or conditions BUT the threshold :(i) must be higher or equal to a lower bound and (ii) must be lower or equal to an upper bound. The lower and upper bound can be defined using a value introduced by the user or based on a percentile of the distribution of expression value for all the genes and across all samples of your dataset. The MinMaxMean option ensures that genes with very low expression values across all the samples will never be considered as active and genes with very high expression across samples are always considered as active (option only available if more than 3 samples are provided by the user).

**References**

[Richelle A, Joshi C, Lewis NE (2019) Assessing key decisions for transcriptomic data integration in biochemical networks. PLOS Computational Biology 15(7): e1007185.](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1007185)