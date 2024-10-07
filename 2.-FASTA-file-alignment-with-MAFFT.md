## Sequence Alignment

1. AliView is capable of performing sequence alignments with MUSCLE, but it can be long to run for large datasets. It is thus advisable to use MAFFT to align sequences. MAFFT can be run within AliView, but it needs some specific configuration and a command-line version of MAFFT available on your computer. The configuration part is tech-savy and thus not shown here. Instead, open the MAFFT webserver:

https://mafft.cbrc.jp/alignment/server/index.html


***


2. Click on the "upload" button and choose the `H1avN2_France_2020-2022.HA.clean.fasta` file. MAFFT has an array of parameters, but the default ones are usually recommended. Go to bottom of the page and click "Submit".

![MAFFT](https://github.com/user-attachments/assets/b258c4ba-e218-4126-8a86-f431719beb05)


***


3. MAFFT webserver results page contains lots of useful information to review your alignement. The fasta file we used here is pretty simple, so these information are not very useful in this particular case. Phylogenetic trees can be computed, but Maximum-Likelihood trees are not available. We will thus use another tool to do it.

![image](https://github.com/user-attachments/assets/9b341eb1-5627-4a44-ad7c-acf08f5d8ab5)

## Quick phylogeny to check that the sequence selection is correct

4. However, a quick Neighbour-Joining tree is still interesting to run to check that the dataset is fine and that sequences are all properly related. For instance, if we had an H3 sequence within an H1 alignement, this could lead to unprecise phylogenies and the H3 sequences should be removed. Click "Tree", tick "On" under Bootstrap, then click "Go!". After the computation is finished, click on "View tree on Phylo.io".

![tree](https://github.com/user-attachments/assets/2f5122cb-6d62-434f-946e-e93c1f23f75b)



***



5. As you can see, the tree doesn't show any outlier branches (very long, separate branches). The genetic distance is also small because the scale is at 0.02. For swine influenza viruses, a scale of 0.10 is usually expected when comparing viruses of different lineages or viruses sampled across a large time-frame. 

![image](https://github.com/user-attachments/assets/51d5a53d-a3a1-4560-bd42-3b8b43a3b08d)

A scale over 1 usually means that you have sequences of extremely different lineages (H1 vs H3, N1 vs N2) and it is not recommended to perform such phylogenies, see the example below of a N1 and N2 tree.

![image](https://github.com/user-attachments/assets/fc3d7198-d84a-4a87-a1b8-62824948b5fb)

## Saving the aligned FASTA file and visualizing it with AliView

6. Right-click on "Fasta format" and click on "Save target as...". Save the file under `H1avN2_France_2020-2022.HA.clean.mafft.fasta`.

![savefasta](https://github.com/user-attachments/assets/6a2da25c-ad88-4659-8f58-e4385c3b16b5)



***



7. Open the `H1avN2_France_2020-2022.HA.clean.mafft.fasta` file with AliView. As you  can see, all sequences are now properly aligned.

![image](https://github.com/user-attachments/assets/54af5724-8f88-47a8-8ebb-b7ef07839a9c)
