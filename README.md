# NHS/NHSII/HPFS/PHS GWAS Studies

## Introduction

The Nurses’ Health Study (NHS), Nurses’ Health Study II (NHSII), Health Professionals Follow-up Study (HPFS), and Physicians’ Health Study (PHS) have collected detailed longitudinal data on multiple exposures and traits from approximately 310,000 participants over the past 40 years. More than 160,000 participants across the four cohorts have provided DNA samples, and more than 50,000 have been genotyped as part of genome-wide association studies (GWAS) of twenty primary outcomes. These studies used different genotyping arrays, making it difficult to analyze secondary phenotypes or share controls across studies. To support secondary analyses, we merged data by genotyping platform family to create six datasets ([Table 1](https://docs.google.com/spreadsheets/d/1i8Tl8p1VM2HMXRtavLaLsO1wxT_JeWH-vtNW7aKhnpw/edit?usp=sharing "Table 1. Numbers of GWAS samples in NHS/NHSII/HPFS/PHS cohorts")). Earlier versions of three of these datasets were described previously [^1].

We performed imputation using three reference panels - 1000 Genomes Project Phase III, Haplotype Reference Consortium (HRC) release I, and Trans-Omics for Precision Medicine (TOPMed) release II. The pooled resource can increase statistical power for GWAS of phenotypes measured across cohorts and support studies of gene–environment interactions as well as studies of rare phenotypes and genotypes.

## GWAS studies and quality control (QC)

Since 2007, a total of twenty-one GWAS have been conducted across these four cohorts ([Table 2](https://docs.google.com/spreadsheets/d/1PLOWKqM6Lb15C3e7IIM1VwsAT7H0VJ1QWsVNZSgGitw/edit?usp=sharing "Table 2. GWAS datasets in NHS/NHSII/HPFS/PHS cohorts")). The primary traits are breast cancer, colon cancer, coronary heart disease, endometrial cancer, endometriosis, glaucoma, gout, kidney stone, mammographic density, melanoma, ovarian cancer, pancreatic cancer, post-traumatic stress disorder, prostate cancer, squamous cell carcinoma, type 2 diabetes, venous thromboembolism, infertility, ulcerative colitis and cognitive function. Samples from these studies were genotyped using six arrays - the Affymetrix 6.0, Illumina HumanHap, Illumina OmniExpress, HumanCore Exome, Illumina OncoArray and Global Screening Array.

Standard quality control procedures were applied to genotyped variants and samples. Both samples and variants were required to have call rates of at least 95%. Autosomal variants were also required to have a Hardy–Weinberg equilibrium p-value greater than 1 × 10⁻⁶. We excluded samples with discordance between reported and genetically inferred sex or with outlying heterozygosity. After assessing relatedness, we excluded one participant from each pair of first-degree relatives.

Most participants in the NHS, NHSII, HPFS, and PHS cohorts were of European ancestry. We excluded participants identified as having non-European or admixed ancestry based on self-report or genetic principal component analysis. After these exclusions, the GWAS datasets included 54,113 participants of European ancestry, with 20,195 from NHS, 16,863 from NHSII, 14,473 from HPFS, and 2,582 from PHS.

## Dataset merging and QC

Merging genotype data across individuals into a dataset of shared variants requires aligning the datasets to a common set of variants. We previously assessed variant overlap within and across three genotyping platform families (Illumina HumanHap, Illumina OmniExpress, and Affymetrix 6.0). Variant overlap was high within each platform family and low across families ([Figure 1](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5354293/figure/pone.0173997.g001/ "Figure 1. The intersections of three platform families")). Even fewer variants were shared across all six platform families. To maximize sample size while retaining as much variant information as possible, we created six GWAS datasets by platform family - the Affymetrix 6.0, Illumina HumanHap, Illumina OmniExpress, HumanCore Exome, Illumina OncoArray and Global Screening Array.

During merging, we removed variants with call rates below 95%. We performed pairwise identity-by-descent (IBD) analyses across the combined datasets to identify duplicate samples and related individuals. Expected duplicates shared the same cohort identifier and had been genotyped in multiple datasets. For each expected duplicate pair, we removed the sample with the lower call rate. For unexpected duplicate pairs with genotype concordance greater than 99%, we removed both individuals. Related individuals, including full siblings, half siblings, and avuncular pairs, were retained in the final datasets.

Across the six datasets, we identified 3,989 duplicate pairs, of which 3,781 were expected. For analyses across all six platform families, 4,197 sample records flagged by the duplicate checks and a few participants who withdrew consent should be excluded ([Table 1](https://docs.google.com/spreadsheets/d/1i8Tl8p1VM2HMXRtavLaLsO1wxT_JeWH-vtNW7aKhnpw/edit?usp=sharing "Table 1. Numbers of GWAS samples in NHS/NHSII/HPFS/PHS cohorts")).

After excluding duplicate samples and participants who withdrew consent, we performed principal component analysis (PCA) with EIGENSTRAT [^2], projecting samples from each dataset using the 1000 Genomes Project European ancestry (EUR) reference panel. We used approximately 33,000 SNPs filtered for low pairwise linkage disequilibrium (LD) using an approach similar to that described by Yu et al.[^3]. We inspected the leading principal components for outliers.

To identify variants that might produce spurious associations, we performed logistic regression analyses restricted to participants originally selected as controls in case-control GWAS. We excluded case-only studies and studies with other designs. In each analysis, we treated the controls from one cohort within one original GWAS as pseudo-cases and used all remaining controls in the same platform dataset as the comparison group.

For example, in the Illumina OmniExpress dataset, we treated NHS controls from the gout GWAS as pseudo-cases. The comparison group comprised controls from the GWAS of gout (HPFS), endometrial cancer (NHS), colon cancer (NHS, HPFS, and PHS), and mammographic density (NHS). We repeated the analysis with each cohort-specific control group serving as the pseudo-cases in turn. For each analysis, we excluded variants with p-values below 5 × 10⁻⁸ before examining the quantile–quantile (Q–Q) plot.

## Imputation

Before imputation, we compared the alleles, strand orientation, and allele frequencies in each dataset with those in the corresponding reference panel. We excluded variants that were absent from the reference panel, had mismatched alleles, or differed in allele frequency by more than 0.2. We also excluded strand-ambiguous A/T and C/G variants with a minor allele frequency greater than 0.4.

We imputed each of the six datasets separately using three reference panels - 1000 Genomes Project Phase III, Haplotype Reference Consortium (HRC) release I, and Trans-Omics for Precision Medicine (TOPMed) release II. We submitted the datasets to the Michigan Imputation Server[^4] for imputation with the 1000 Genomes and HRC panels and to the TOPMed Imputation Server[^4][^5] for imputation with the TOPMed panel. Both servers used Eagle[^6] for genotype phasing and Minimac[^7] for imputation. The quality of imputation was estimated by [Rsq and EmpRsq](https://genome.sph.umich.edu/wiki/Minimac3_Info_File) in Minimac info files. [Table 3](https://docs.google.com/spreadsheets/d/1ZvKsZV6QUEOUaDbSpbEz1DAIyOmCzqQewoc9nMYz55I/edit?usp=sharing "Table 3. Rsq and EmpRsq summary for 6 datasets and 3 imputation reference panels") summarizes the Rsq and EmpRsq imputation quality metrics for each of the six datasets across the three reference panels.

## Data access statement

The Nurses' Health Study (NHS), Nurses' Health Study II (NHSII), Health Professionals Follow Up Study (HPFS) welcome new collaborations and strive to make establishing them as simple and transparent as possible. Limits are not placed on scientific questions or methods, and there is no requirement for co-authorship. Investigators interested in collaborations are invited to fill out a simple form for [internal investigators](https://docs.google.com/forms/d/e/1FAIpQLSfCkvXpW59_sDFOEzyM0m0c3Z0Iqv1o-0WB6UdkpWZRfc3Pqg/viewform?c=0&w=1 "Collaboration request form for internal investigators") and [external investigators](https://docs.google.com/forms/d/e/1FAIpQLScAPV23ZIBpkk9CyEJ1OcFJjMol9elKEpLYnPu7g3PgBL57XA/viewform "Collaboration request form for external investigators") that asks about the details of the collaboration. Every two weeks, new collaboration requests are reviewed based on feasibility. The vast majority of requests are approved.

With collaboration approval, [standard operating procedure](https://docs.google.com/document/d/1h_R-4eCrtlEWQWCJEF5JPGe8nv2MGXQ44iLeYrmFDE8/edit?usp=sharing "standard operating procedure") for data analysis is available upon request.


## References
[^1]: Lindström S, Loomis S, Turman C, Huang H, Huang J, Aschard H, et al. A comprehensive survey of 
genetic variation in 20,691 subjects from four large cohorts.
[PLoS ONE.(2017); PMID: 28301549](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5354293/)

[^2]: Price AL, Patterson NJ, Plenge RM, Weinblatt ME, Shadick NA, Reich D. Principal components analysis corrects for stratification in genome-wide association studies. [Nature genetics. 2006;38(8):904–9. 10.1038/ng1847](https://pubmed.ncbi.nlm.nih.gov/16862161/)

[^3]: Yu K, Wang Z, Li Q, Wacholder S, Hunter DJ, Hoover RN, et al. Population substructure and control selection in genome-wide association studies. [PloS one. 2008;3(7):e2551 PubMed Central PMCID: PMC2432498. 10.1371/journal.pone.0002551](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2432498/)

[^4]: Das S, Forer L, Schönherr S, Sidore C, Locke AE, Kwong A, Vrieze S, Chew EY, Levy S, McGue M, Schlessinger D, Stambolian D, Loh PR, Iacono WG, Swaroop A, Scott LJ, Cucca F, Kronenberg F, Boehnke M, Abecasis GR, Fuchsberger C. Next-generation genotype imputation service and methods. [Nat Genet 48, 1284–1287 (2016).](https://www.ncbi.nlm.nih.gov/pubmed/27571263)

[^5]: Taliun, D. et al. (2019) Sequencing of 53,831 diverse genomes from the NHLBI TOPMed Program. [Biorxiv, doi:10.1101/563866](https://www.biorxiv.org/content/10.1101/563866v1) 

[^6]: Loh, P.-R., Danecek, P., Palamara, P. F., Fuchsberger, C., A Reshef, Y., K Finucane, H., Schoenherr, S., Forer, L., McCarthy, S., Abecasis, G. R., Durbin, R., & L Price, A. (2016). Reference-based phasing using the Haplotype Reference Consortium panel. [Nature Genetics, 48(11), 1443–1448](http://dx.doi.org/10.1038/ng.3679) 

[^7]: Fuchsberger, C., Abecasis, G. R., & Hinds, D. A. (2014). minimac2: faster genotype imputation. [Bioinformatics, 31(5), 782–784](https://doi.org/10.1093/bioinformatics/btu704) 


