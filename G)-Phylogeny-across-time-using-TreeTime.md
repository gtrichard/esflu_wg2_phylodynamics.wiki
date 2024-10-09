## What is TreeTime

TreeTime is a maximum-likelihood phylodynamic analysis toolkit. Its main advantage compared to Bayesian approaches is speed and ease of use. It is however less modular, less accurate and more limited than BEAST or BEAST2. The webserver version of TreeTime has only few options compared to the command-line version, which for instance allows viral population dynamics computation using skyride approaches, or phylodynamic analyses by calculating the transition between discrete variables along time-scaled phylogenies: https://treetime.readthedocs.io/en/latest/tutorials/mugration.html


## Getting the data

Based on the temporal signal checks done with TempEst, we chose to continue using the complete HA dataset. TreeTime takes as input a fasta, a metadata csv file containing atleast the sequence names and the dates, and optionally a tree file.

For our case, get the following precomputed data, which corresponds to the IQ-TREE file and MAFFT fasta file that were computed during the previous parts of the training:

- FASTA file: https://github.com/gtrichard/esflu_wg2_phylodynamics/blob/main/dataset/FASTA%20timescale/H1avN2_France_2020-2022.HA.mafft._.fasta
- IQ-TREE contree file: https://github.com/gtrichard/esflu_wg2_phylodynamics/blob/main/dataset/FASTA%20timescale/H1avN2_France_2020-2022.HA.mafft.fasta.contree
- CSV metadata file (contains the samples dates and county): https://github.com/gtrichard/esflu_wg2_phylodynamics/blob/main/dataset/FASTA%20timescale/metadata_.csv

The metadata file looks like this:

```
name, date, county
A_sw_France_44-200139_2020_NE_44_2020.30277777778, 2020.30277777778, 44
A_sw_France_56-200169_2020_PSE_56_2020.34166666667, 2020.34166666667, 56
A_sw_France_22-200322_2020_NPS_22_2020.39444444444, 2020.39444444444, 22
A_sw_France_22-200286_2020_NE_22_2020.41388888889, 2020.41388888889, 22
A_sw_France_22-200278_2020_NE_22_2020.425, 2020.425, 22
```


**Since IQ-TREE replaces `/` by `_` in the sequence names in the contree file, we had to do the same for the fasta file and the metadata file so that TreeTime can associate the tree branches to the fasta sequences and the metadata (date, county). This can be done with any text editor using Ctrl+H.**


## Launching TreeTime

1. Visit the TreeTime website: https://treetime.biozentrum.unibas.ch/ and click on the "Time-tree inference" button.

![image](https://github.com/user-attachments/assets/2984972d-8690-4cec-9b25-934548c0e20d)

2. Click on Newick and select `H1avN2_France_2020-2022.HA.mafft.fasta.contree`, click on Fasta and select `H1avN2_France_2020-2022.HA.mafft._.fasta` file, click on CSV and select `metadata_.csv`.

![treetime](https://github.com/user-attachments/assets/5c93222e-70e2-488c-aaaf-13a490cd37a0)



## Reviewing the TreeTime results

3. By default TreeTime displays the phylogenetic tree colored by time. Hovering the nodes will display all information about the sequence (name, metadata, dates, etc).

![image](https://github.com/user-attachments/assets/6949e944-7925-4c10-b6fb-79fad6a1637e)


***


4. You can choose to change the color the branches by county, which corresponds to different parts of France:

![image](https://github.com/user-attachments/assets/16ad653f-00ca-4390-b0b3-5fd6635cf0af)


***



5. The distance-to-root plot is also displayed, which corresponds to the same information previously calculated with TempEst. The rooting method in TreeTime being different compared to TempEst, the R² can vary:

![image](https://github.com/user-attachments/assets/6a6a564d-b0c5-4e85-9360-f49109113ef2)


## Exporting the TreeTime results


6. It is possible to export the graphics, including the tree, into a modifiable format to later include these graphics in a figure for a paper. Using Chrome, on the TreeTime result page press `Ctrl+P`, in **Destination** select `Save as PDF`, in **Layout** select `Landscape`, then click **More settings** and in **Scale** select `Custom` and use the value `50`. Finally click `Save` and save the PDF file. This PDF file will later be able to be opened with Inkscape (free) or Adobe Illustrator (paid) to add text, change line width, change dots colors, etc (not covered in this training school). Changing the size of the Chrome window will change the aspect of the resulting tree (height, width, spacing between nodes, etc).


![treetime_export](https://github.com/user-attachments/assets/9e971ad3-9c65-4442-a20b-2583454a3466)



***


7. Click the "Download results (.zip)" button on the TreeTime result page. You can check the output files description by clicking "List of files in download archive".
![image](https://github.com/user-attachments/assets/f6abe6b2-43d6-46ab-8824-3bc443e45dbf)
 

***



8. There is sadly no proper way of displaying TreeTime time-scaled trees outside of what TreeTime produces on the webserver with real accuracy: the output nexus and nwk trees do not contain the temporal information. Only the tree.json file contains the information and only TreeTime can make use of it. Using FigTree you can load the .nwk tree and adjust the scale factor to match the branches dates such as seen below, but this remains unprecise and not acceptable for publication purposes.

![image](https://github.com/user-attachments/assets/99c0ecda-0d8a-45ab-aac5-974b97a5fb9b)

