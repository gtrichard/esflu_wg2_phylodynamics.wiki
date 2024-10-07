## Launching IQ-TREE

1. There are several tools able to compute Maximum-likelihood (ML) phylogenies. One issue with ML phylogenies is that they can be long to run compared to Neighbour-joining (NJ) phylogenies which are faster but often less accurate. IQ-TREE mixes the best of both worlds thanks to ultrafast bootstrapping (UFBoot) allowing fast ML phylogenies computations, notably by measuring the phylogenies likeliness to cut superfluous bootstraps (for instance computing 250 bootstraps instead of 1000).

From the IQ-TREE FAQ:

`The ultrafast bootstrap (UFBoot) feature (-bb option) was published in ([Minh et al., 2013](https://doi.org/10.1093/molbev/mst024)). One conclusions from the analysis of many gene trees is that UFBoot support values are more unbiased: 95% support correspond roughly to a probability of 95% that a clade is true. So this has a different meaning than the normal (more conservative) bootstrap supports. For UFBoot, you should only start to rely on a branch if its support is >= 95%. Thus, the interpretations are different and you should not compare BS% with UFBoot% directly.`

`Moreover, it is recommended to also perform the SH-aLRT test ([Guindon et al., 2010](https://doi.org/10.1093/sysbio/syq010)), e.g., by adding -alrt 1000 into the IQ-TREE command line. Each branch will then be assigned with SH-aLRT and UFBoot supports. One would be more confident if a clade has its SH-aLRT >= 80% and UFboot >= 95%.`


***


2. Visit the IQ-TREE webserver here: http://iqtree.cibiv.univie.ac.at/ . Click on "Browse" and select the `H1avN2_France_2020-2022.HA.clean.mafft` file. In "Sequence Type" select "DNA". In "Model Selection" tick the "Yes [+R]" for Free rate heterogeneity. It will test more nucleotide substitution models, which can slow down the IQ-TREE run for large datasets. Verify that the ultrafast bootstrap option is activated, as well as the SH-aLRT branch test and click on "Submit Job".

![iqtree](https://github.com/user-attachments/assets/4f815c3d-6129-4db9-9f39-bd5510d755d3)



***

3. The IQ-TREE run is now launched and will construct a Maximum-likelihood phylogeny based on 1000 ultrafast bootstraps. You can follow the run progression by refreshing the web page. The "Run log" window gives you information regarding the run progress:

![image](https://github.com/user-attachments/assets/a5a316fb-8523-4720-9478-69d2aafca315)

The first part of the run is an automatic model selection. The best fitting model selected is displayed at the end of the section.

![image](https://github.com/user-attachments/assets/64d21647-a0c2-4562-a7e1-1ff4f7cf6daf)

IQ-TREE then tests different candidate trees and performs the ultrafast bootstraps as well as the SH-aLRT branches test.

![image](https://github.com/user-attachments/assets/5dbbe5da-845f-49c6-b70a-ac824c3bdbf0)

4. Refresh the page. When the job status is on "Success" click on "Download selected jobs".

![image](https://github.com/user-attachments/assets/deebae62-c261-413b-8791-49bcf472f2b0)



## Getting and checking the IQ-TREE outputs.

5. Extract the zip. Multiple files are visible: 

- .iqtree: IQ-TREE results.
- .log: IQ-TREE log file (to verify if there were any errors during the run).
- .treefile: maximul-likelihood tree file computed after ultrafast bootstrap, contains the SH-aLRT support (%) (/ aBayes support, not shown here because we did not select the option) / UFBoot branch support. 
- .contree: same as treefile but only contains UFBoot branch support.

![image](https://github.com/user-attachments/assets/3414dd7c-5f2a-4874-8f9c-da5878896755)



***

6. Open FigTree (if the `.exe` doesn't work, simply open the `lib/figtree.jar` file). Click on File > Open > select the IQ-TREE .treefile.

![figtreeopen](https://github.com/user-attachments/assets/c0ef32b9-144e-48fe-9e97-2e747f736985)


***

7. Change the nodes label to display the SH-aLRT / UFBoot branch support.

![figtreelabels](https://github.com/user-attachments/assets/c41c68e3-d37c-49c8-8bd3-978eb2f4ff6a)


***

8. Keep in mind that IQ-TREE uses the first sequence in the FASTA file as the tree root, and this can be an issue. Here the root doesn't seem to be the best sequence. It is usually advisable to use the oldest sequence as your root, but for the presented dataset, the sequences dates have not been given yet. This is done automatically in the next step with TreeTime. However in FigTree you can reroot the tree by selecting a given node and clicking "Reroot".

![rooting](https://github.com/user-attachments/assets/af0630e2-bf14-425b-9a65-6cf878fc9621)
