# ESFLU WG2 Training School

## Prior to the start of the Training School:

Make sure you install the following tools and that they are working on the computer you will bring to the training school:

* Windows:
   * AliView (sequence alignment viewer and editor): https://ormbunkar.se/aliview/downloads/windows/windows-version-1.28/without_installer_version/
   * Figtree(phylogenetic trees viewer and editor): https://github.com/rambaut/figtree/releases/download/v1.4.4/FigTree.v1.4.4.zip
   * Beast: https://beast.community/install_on_windows
   * TempEst: http://tree.bio.ed.ac.uk/download.html?name=tempest&id=102&num=2
   * Tracer: https://github.com/beast-dev/tracer/releases/download/v1.7.2/Tracer.v1.7.2.zip

* Mac:
   * AliView (sequence alignment viewer and editor): https://ormbunkar.se/aliview/downloads/mac/AliView-1.28-app.zip
   * Figtree(phylogenetic trees viewer and editor): https://github.com/rambaut/figtree/releases/download/v1.4.4/FigTree.v1.4.4.dmg
   * Beast: https://beast.community/install_on_mac
   * TempEst: http://tree.bio.ed.ac.uk/download.html?name=tempest&id=102&num=1
   * Tracer: https://github.com/beast-dev/tracer/releases/download/v1.7.2/Tracer.v1.7.2.dmg

* Linux: 
   * AliView (sequence alignment viewer and editor): https://ormbunkar.se/aliview/downloads/linux/linux-version-1.28/
   * Figtree(phylogenetic trees viewer and editor): https://github.com/rambaut/figtree/releases/download/v1.4.4/FigTree_v1.4.4.tgz
   * Beast: https://beast.community/install_on_unix
   * TempEst: http://tree.bio.ed.ac.uk/download.html?name=tempest&id=102&num=3
   * Tracer: https://github.com/beast-dev/tracer/releases/download/v1.7.2/Tracer_v1.7.2.tgz

## Travelling to the training school

The training will take place at IZSLER headquarters located at [Via Antonio Bianchi, 7/9, 25124 Brescia BS, Italie](https://www.google.com/maps/place//data=!4m2!3m1!1s0x4781760a7990b429:0xe0f719002ed20e3e?sa=X&ved=1t:8290&ictx=111)

The easiet to reach Brescia is to take a flight to BGY (Bergame Airport) and then the Autostradale 150 (1h, 12€) from the airport directly to Brescia. There's a connection available every hour: https://autostradale.it/?lang=en-GB


## Accommodation

The hotels nearest to the IZSLER headquarters are the following and will allow you to reach the IZSLER headquarters by foot. The daily allowance should be around 201€ per day, according to COST action 2022 rates. You will be reimbursed by the COST after the training school end:
- Hotel Paul VI Center: https://booking.paolovi.it/premium/index.html?id_stile=18912&tst_prntz=si&headvar=ok&lingua_int=eng&id_albergo=24842&dc=4912
- B&B Hotel Brescia: https://www.hotel-bb.com/en/hotel/brescia
- Novotel Brescia 2: https://all.accor.com/hotel/A0Z4/index.en.shtml

## Program

**Day 1 - 16/10/2024**
  * 9h00 - 12h00:
    - Welcome everyone! Short roundtable to know each other a bit better.
    - [Phylogenetics principles, theoretical part](https://github.com/gtrichard/esflu_wg2_phylodynamics/wiki/Viruses-evolution-and-how-to-study-it-using-Phylogenetics)
    - Training school dataset presentation.
    - Fasta format: how your sequences are stored and how to encode your metadata in the fasta headers.

  * 13h00 - 18h00:
    - Sequence alignment using MAFFT webserver.
    - Sequence visualisation and cleaning using AliView.
    - Phylogenetic tree computation using IQTree webserver.
    - Phylogenetic tree visualisation using FigTree.
    - Advantages of ultra fast bootstraps compared to neighbour joining trees.



**Day 2 - 17/10/2024** 
  * 9h00 - 12h00:
    - Verifying the temporal signal of your dataset using TempEst.
    - Time-scaled phylogenetic tree computation using TreeTime webserver.
    - Time tree visualisation using FigTree.

  * 13h00 - 18h00:
    - Phylodynamics: theoretical presentation and examples.
    - Model selection XMLs creation using BEAUTi.
    - Phylogenetic tree computation with Beast (mock).
    - Determination of the most appropriate Model using Tracer: a tale of caterpillar, wiggles and MLE.


**Day 3 - 18/10/2024**
  * 9h00 - 12h00:
    - Final run XML creation using BEAUTi (short).
    - Phylogenetic tree computation with Beast (mock).
    - Verification of the Beast output with Tracer (short).
    - MCC Tree generation using TreeAnnotator. 
    - Visualisation of the final tree in FigTree.
    - Bayes Factors: how to verify them and what they tell you about your dataset.

  * 13h00 - 16h00:
    - Visualisation of the spatiotemporal relationships using EvoLaps server.
    - If time allows: Markov Jumps - how to calculate them using BEAST and how to interpret them.
    - Closing remarks and open discussions about the training.