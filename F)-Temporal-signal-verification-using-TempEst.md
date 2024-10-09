# Background concerning time-scaled phylogenies

## Heterochronous genetic data sets

This text is based on the [TempEst article](https://academic.oup.com/ve/article/2/1/vew007/1753488) https://academic.oup.com/ve/article/2/1/vew007/1753488

Gene sequences are denoted ‘heterochronous’ (or measurably evolving) if they have been obtained from natural populations at evolutionarily distinct points in time. In this context, two sampling times are ‘evolutionarily distinct’ if genetic sequences sampled at those times differ by a measurable amount of nucleotide or amino acid substitution within the sampled population (Drummond et al. 2003).

Heterochronous data sets are in opposition to ‘isochronous’ data sets, i.e. alignments that contain sequences sampled simultaneously, or over a time range whose duration is trivial compared to the evolutionary timescale of the species under investigation.


***



![461828_1_En_10_Fig1_HTML](https://github.com/user-attachments/assets/bc0c54f0-7dba-43e6-915c-6ac82cf03cce)

Figure: a) Isochronous phylogeny, b) heterochronous phylogeny, c) heterochronous temporal signal representation ([reference](https://link.springer.com/chapter/10.1007/978-3-030-60181-2_10))


***

Many RNA viruses evolve so rapidly that sequences sampled only weeks or months apart may be evolutionarily distinct, and as such their sequences and sampling times constitute heterochronous data sets, such as Influenza A virus related data.

The sampling dates of IAV sequences thus contain information about the rate of sequence evolution and consequently such data sets can be used to directly infer molecular phylogenies on a natural timescale of months or years.

Phylogenies whose branch lengths represent time (‘time trees’ or ‘clock trees’) have advantages over those measured as genetic distance, as the timescale provides a common frame of reference that enables evolutionary change to be directly compared with known historical events.


## Why checking a data set temporal signal is important to make time trees

To make time-scaled phylogenies, for instance using maximum-likelihood methods with TreeTime or Bayesian methods with BEAST or BEAST2, it is important to check the sequences temporal signal.

In other words, there must be sufficient genetic change between sampling times to reconstruct a statistical relationship between genetic divergence and time. This is particularly important for Bayesian inference approaches such as those implemented in BEAST, because the molecular clock models employed are statistically conditioned on having an evolutionary rate greater than zero, which lead to statistically well-supported timescale even when none exists.

If the temporal signal is weak, time-scaled phylogenies methods will struggle to converge which will lead to unprecise or erroneous time-scale, thus leading to potential misinterpretation of a virus evolution across time (and space).

## How TempEst allows you to check the temporal signal of a data set

Given a molecular phylogeny and the dates of sampling for each sequence, TempEst uses an interactive regression approach to explore the association between genetic divergence through time and sampling dates. TempEst can be used to:

- Assess whether there is sufficient temporal signal in the data to proceed with phylogenetic molecular clock analysis
- Identify sequences whose genetic divergence and sampling date are incongruent. 

Examination of the latter can help identify data quality problems, including errors in data annotation, sample contamination, sequence recombination, or alignment error.

![image](https://github.com/user-attachments/assets/96f67a09-dfa7-4a45-b0df-65adec429d96)



***

# How to use TempEst to assess a data set temporal signal

## TempEst software
This part uses TempEst, if you do not have TempEst installed, be sure to install it using the following links:
- Windows: http://tree.bio.ed.ac.uk/download.html?name=tempest&id=102&num=2
- Mac: http://tree.bio.ed.ac.uk/download.html?name=tempest&id=102&num=1
- Linux: http://tree.bio.ed.ac.uk/download.html?name=tempest&id=102&num=3

## Getting the data set

1. The same data set as the previous parts of the training will be used (H1avN2 swIAV diversity in France), but this time with the sampling dates for each sequence. Download the data here (click on the small "download raw file" button on the page): https://github.com/gtrichard/esflu_wg2_phylodynamics/blob/main/dataset/FASTA%20timescale/H1avN2_France_2020-2022.HA.mafft.fasta

![image](https://github.com/user-attachments/assets/d4fdffd4-48e5-4c4c-a2de-dca69845b98c)


2. Open the fasta file with AliView. As you can see, all the sequences metadata have been added within the fasta file header. Dates can be stored in decimal way as seen here, or using the YYYY-MM-DD format. Alternatively, the metadata can be part of an external csv or txt file with the exact sequence name as the first column.

![image](https://github.com/user-attachments/assets/d893dce3-8f54-481f-a18b-0c8af03012f8)

## Loading data into TempEst

3. TempEst takes as input phylogenetic trees. From the `FASTA timescale/H1avN2_France_2020-2022.HA.mafft.fasta` file, a maximum-likehood tree has already been computed using IQ-TREE. Dowload it here: https://github.com/gtrichard/esflu_wg2_phylodynamics/blob/main/dataset/FASTA%20timescale/H1avN2_France_2020-2022.HA.mafft.fasta.contree


4. Open TempEst (if the .exe does not work, open the `lib/tempest.jar` file) and select the `H1avN2_France_2020-2022.HA.mafft.fasta.contree` file. Click on "Parse Dates" and make sure that "Defined just by its order" and "last" are selected. Make sure that "Parse as a number" is selected.

![tempest_input](https://github.com/user-attachments/assets/0ab5c17d-7e36-4e79-88e6-6cad8d899819)


**If the data were stored as calendar dates (YYYY-MM-DD) format in a separate file, "Import Dates" should be chosen, followed by "Parse as a calendar date".**



***


5. Click on the "Tree" panel. This corresponds to the phylogenetic tree display. You can change the font size and the expansion to better see the tree.

![tempest_tree](https://github.com/user-attachments/assets/20424e3d-abc5-457f-b73c-19fd1d9905cb)



***


6. Click on "best-fitting root" to assign a root to this unrooted tree.

![image](https://github.com/user-attachments/assets/8460044d-6dc9-42f6-9fe7-4d169e4109e2)



***


7. Click on the Root-to-tip panel. This displays the sequences root-to-tip genetic distance based on the phylogeny (Y) versus the sequences sampling time (X). We can see that the temporal signal is good as most sequences fall along the slope and the R² is equal to 0.61 while the correlation coefficient is equal to 0.78.

![image](https://github.com/user-attachments/assets/8e0d8f9e-ad2e-4ed8-baa6-177464653f22)

A dataset with a bad temporal signal would look like this for instance (R² = 0.21, for more details, check the [TempEst article](https://academic.oup.com/ve/article/2/1/vew007/1753488)):

![image](https://github.com/user-attachments/assets/a0dd1c7d-2eba-4093-a6ea-7905de93b2c7)


***

8. However, few sequences deviate from the slope. Hold-click on around these dots while holding the "Shift" key or your keyboard. This will highlight the sequences on the other panels such as the tree panel. 

![tempest_select_dots](https://github.com/user-attachments/assets/1c663474-fe75-429b-853f-33c3d2961487)

9. Such sequences could be checked more thoroughly before to see if there are any quality issues or mislabeled sampling dates. This can be done by opening the FASTA file with AliView and checking the sequences whose names are highlighted in the TempEst tree and correcting the dates that have been mislabelled, or removing the low quality sequences.

10. Since this dataset concerns a swine influenza A virus during its epizootic phase, and corresponds to a non-exhaustive sampling since swine influenza is not a notifiable disease, we choose to keep these sequences as they could hold important information and likely deviate from the slope due to insufficient sampling (and we also know that the sequences and the alignment are of good quality).

11. We can now perform time-scaled phylogenetic analyses (be it TreeTime or BEAST) with confidence on this data set.
