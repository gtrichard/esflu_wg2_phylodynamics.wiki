[![image](https://github.com/user-attachments/assets/ae1caace-2451-40ed-b367-3c5f4a4947e8)](https://doi.org/10.5281/zenodo.14234798)


## ESFLU WG2 Training School: Phylogenetics and Phylodynamics from Zero to Hero

This training school will guide you from how to make, use and modify and align fasta files, make maximum-likelihood time-scaled phylogenies, up to performing phylodynamic and phylogeographic analyses with BEAST. Everything can be followed remotely thanks to short GIFs and step-by-step guides.


## Citation

**If you use the methods described in this repository Wiki, please cite the following:**

**Richard, G., Byrne, A. M. P., Cavicchio, L., Chiapponi, C., Prosperi, A., & Fusaro, A. (2024, November 28). ESFLU WG2 Training School: Phylogenetics and Phylodynamics from Zero to Hero. Zenodo. https://doi.org/10.5281/zenodo.14234798**


## Authors

Gautier Richard [![id](https://github.com/user-attachments/assets/74994734-59ee-4f2d-98b1-a6f18b69cc9a)](https://orcid.org/0000-0003-3663-4569) <sup>1</sup>, Alexander M. P. Byrne [![id](https://github.com/user-attachments/assets/74994734-59ee-4f2d-98b1-a6f18b69cc9a)](https://orcid.org/0000-0002-7448-8200) <sup>2</sup>, Lara Cavicchio [![id](https://github.com/user-attachments/assets/74994734-59ee-4f2d-98b1-a6f18b69cc9a)](https://orcid.org/0000-0002-6464-5065) <sup>3</sup>, Alice Fusaro [![id](https://github.com/user-attachments/assets/74994734-59ee-4f2d-98b1-a6f18b69cc9a)](https://orcid.org/0000-0002-7448-8200) <sup>3</sup>.

1: ANSES Ploufragan‑Plouzané‑Niort Laboratory (ANSES-PPN), Swine Virology Immunology Unit, Ploufragan, France.

2: Worldwide Influenza Centre, The Francis Crick Institute, London, United Kingdom.

3: Istituto Zooprofilattico Sperimentale delle Venezie (IZSVe), Viral Genomics and Transcriptomics, Padova, Italy.

## Local Organizers

Chiara Chiapponi [![id](https://github.com/user-attachments/assets/74994734-59ee-4f2d-98b1-a6f18b69cc9a)](https://orcid.org/0000-0001-8808-4680) <sup>4</sup>, Alice Prosperi  [![id](https://github.com/user-attachments/assets/74994734-59ee-4f2d-98b1-a6f18b69cc9a)](https://orcid.org/0000-0002-1134-9764) <sup>4</sup>

4: Istituto Zooprofilattico Sperimentale della Lombardia ed Emilia Romagna, Brescia, Italy.


## Funding

ESFLU COST Action (CA21132):
- https://www.cost.eu/actions/CA21132/
- https://swineflu.eu/

![image](https://github.com/user-attachments/assets/9c0940c7-1cfe-4894-b798-75d4cee3aec8) ![image](https://github.com/user-attachments/assets/402c4df1-efbc-46bb-bc69-429a82c48fef)


***


## Prior to the start of the Training School:

Make sure you install the following tools and that they are working on the computer you will bring to the training school:

* Windows:
   * AliView (sequence alignment viewer and editor): https://ormbunkar.se/aliview/downloads/windows/windows-version-1.28/without_installer_version/
   * Figtree(phylogenetic trees viewer and editor): https://github.com/rambaut/figtree/releases/download/v1.4.4/FigTree.v1.4.4.zip
   * Beast: https://beast.community/install_on_windows
   * TempEst: http://tree.bio.ed.ac.uk/download.html?name=tempest&id=102&num=2
   * Tracer: https://github.com/beast-dev/tracer/releases/download/v1.7.2/Tracer.v1.7.2.zip
   * BEAGLE: https://github.com/beagle-dev/beagle-lib/wiki/WindowsInstallInstructions

* Mac:
   * AliView (sequence alignment viewer and editor): https://ormbunkar.se/aliview/downloads/mac/AliView-1.28-app.zip
   * Figtree(phylogenetic trees viewer and editor): https://github.com/rambaut/figtree/releases/download/v1.4.4/FigTree.v1.4.4.dmg
   * Beast: https://beast.community/install_on_mac
   * TempEst: http://tree.bio.ed.ac.uk/download.html?name=tempest&id=102&num=1
   * Tracer: https://github.com/beast-dev/tracer/releases/download/v1.7.2/Tracer.v1.7.2.dmg
   * BEAGLE: https://github.com/beagle-dev/beagle-lib/wiki/MacInstallInstructions

* Linux: 
   * AliView (sequence alignment viewer and editor): https://ormbunkar.se/aliview/downloads/linux/linux-version-1.28/
   * Figtree(phylogenetic trees viewer and editor): https://github.com/rambaut/figtree/releases/download/v1.4.4/FigTree_v1.4.4.tgz
   * Beast: https://beast.community/install_on_unix
   * TempEst: http://tree.bio.ed.ac.uk/download.html?name=tempest&id=102&num=3
   * Tracer: https://github.com/beast-dev/tracer/releases/download/v1.7.2/Tracer_v1.7.2.tgz
   * BEAGLE: https://github.com/beagle-dev/beagle-lib/wiki/LinuxInstallInstructions


## Program

**Day 1 - Wednesday 16/10/2024**
  * 9h00 - 13h00:
    - Welcome everyone! Short roundtable to know each other a bit better.
    - [Phylogenetics principles, theoretical part](https://github.com/gtrichard/esflu_wg2_phylodynamics/wiki/0%29-Principles-of-virus-phylogenetics)
    - [Training school dataset presentation.](https://github.com/gtrichard/esflu_wg2_phylodynamics/wiki/1%29-Training-data-set-presentation)
    - [Fasta files manipulation and cleaing using AliView.](https://github.com/gtrichard/esflu_wg2_phylodynamics/wiki/A%29-FASTA-file-manipulation-and-cleaning)

  * 14h00 - 18h00:
    - [Sequence alignment using MAFFT webserver.](https://github.com/gtrichard/esflu_wg2_phylodynamics/wiki/B%29-FASTA-file-alignment-with-MAFFT)
    - [Phylogenetic tree computation using IQTree webserver.](https://github.com/gtrichard/esflu_wg2_phylodynamics/wiki/C%29-Maximum%E2%80%90likelihood-phylogeny-with-IQ%E2%80%90TREE)
    - [Phylogenetic tree visualisation using FigTree.](https://github.com/gtrichard/esflu_wg2_phylodynamics/wiki/D%29-Phylogenies-visualization-using-FigTree)
    - [Advantages of ultra fast bootstraps compared to neighbour joining trees.](https://github.com/gtrichard/esflu_wg2_phylodynamics/wiki/E%29-NJ-vs-ML-phylogeny-reconstruction)


**Day 2 - Thursday 17/10/2024** 
  * 9h00 - 13h00:
    - [Verifying the temporal signal of your dataset using TempEst.](https://github.com/gtrichard/esflu_wg2_phylodynamics/wiki/F%29-Temporal-signal-verification-using-TempEst)
    - [Time-scaled phylogenetic tree computation using TreeTime webserver.](https://github.com/gtrichard/esflu_wg2_phylodynamics/wiki/G%29-Phylogeny-across-time-using-TreeTime)

  * 14h00 - 18h00:
    - [Phylodynamics: theoretical presentation and examples.](https://github.com/gtrichard/esflu_wg2_phylodynamics/wiki/H%29-Phylodynamics:-theory)
    - [Model selection XMLs creation using BEAUTi.](https://github.com/gtrichard/esflu_wg2_phylodynamics/wiki/I%29-Model-selection-XMLs-creation-using-BEAUTi)
    - [Phylogenetic tree computation with Beast (mock).](https://github.com/gtrichard/esflu_wg2_phylodynamics/wiki/J%29-Phylogenetic-tree-computation-with-BEAST-(mock))
    - [Determination of the most appropriate Model using Tracer: a tale of caterpillar, wiggles and MLE.](https://github.com/gtrichard/esflu_wg2_phylodynamics/wiki/K%29-Determination-of-the-most-appropriate-Model-using-Tracer:-a-tale-of-caterpillar,-wiggles-and-MLE.)

  * Convivial evening in Brescia.

**Day 3 - Friday 18/10/2024**
  * 9h00 - 13h00:
    - [MCC Tree generation using TreeAnnotator.](https://github.com/gtrichard/esflu_wg2_phylodynamics/wiki/L%29-Combining-Analysis-Outputs-and-Computation-of-the-Maximum-Clade-Credibility-Tree)
    - [Visualisation of the final tree in FigTree.](https://github.com/gtrichard/esflu_wg2_phylodynamics/wiki/M%29-Timescale-BEAST-MCC-tree-visualisation-with-FigTree)
    - [Phylodynamic analyses with BEAST: GMRF Skyride viral population reconstruction and Markov Jumps/Rewards](https://github.com/gtrichard/esflu_wg2_phylodynamics/wiki/N%29-BEAST-Phylodynamic-analyses)

  * 14h00 - 16h00:
    - [Phylodynamic analyses with BEAST: Bayes Factors](https://github.com/gtrichard/esflu_wg2_phylodynamics/wiki/N%29-BEAST-Phylodynamic-analyses#bayes-factors)
    - [BEAST and Evolaps: phylogeographic analyses](https://github.com/gtrichard/esflu_wg2_phylodynamics/wiki/O%29-BEAST-&-EvoLaps-Phylogeographic-Analysis)
    - Closing remarks and open discussions about the training.
