This part of the training assumes that you already know how to use BEAUti to generate BEAST XML files to test different models, how to run BEAST XML files, how to check which are the best models with Tracer and by checking mle log files, and how to generate mcc trees using TreeAnnotator. Reminders are still given in the steps below. If that is not the case, start from here: https://github.com/gtrichard/esflu_wg2_phylodynamics/wiki/I)-Model-selection-XMLs-creation-using-BEAUTi)


## Making the XML file with BEAUti

0. Necessary files:

- FASTA file: https://github.com/gtrichard/esflu_wg2_phylodynamics/blob/main/dataset/FASTA%20timescale/H1avN2_France_2020-2022.HA.mafft.fasta
- lattitude longitude metadata file: https://github.com/gtrichard/esflu_wg2_phylodynamics/blob/main/dataset/BEAST%20continuous%20results/jittered_headers_lat_lon.txt

1. Open BEAUti. Import the fasta file, set the tips date, create two new traits (one for the lattitude and one for the longitude). Select the two traits by holding the `Shift` key and create a new partition from these two traits.

![beauti_location](https://github.com/user-attachments/assets/cf32909a-6d41-4fd5-9071-e56c6b7d65e6)

**The provided file coordinates are randomly jittered by a wide margin (up to 100km) to protect the original location of the samples and the links thus do not correspond to real life data. The sequences data set is also partial**.

***

2. Select the models and tick that the bivariate trait is corresponding to lattitude and longitude.

![beauti_model_continuous](https://github.com/user-attachments/assets/878aa45b-c9b7-480b-a097-2fd26f9a79b7)

***

3. If several samples have the exact same location, it is recommended to tick the jittered option such as in the example above, as otherwise, errors will happen during the BEAST run:

![same_locations_sampled_error](https://github.com/user-attachments/assets/7eb92566-cc07-43db-9c84-f5cb1344ddb1)

## BEAST

4. Run the XML with BEAST through the BEAST interface or through command-line.

## Tracer & TreeAnnotator

5. Once the BEAST runs are finished, verify that the chosen model is adequate with Tracer by openning the .log.txt file and thanks to the MLE analyses likelihood values. In Tracer, note how many trees must be discarded to keep the converging part of the joint trace, open TreeAnnotator, select the .trees.txt file and generate the MCC tree. You can download an example continuous analysis resulting mcc tree here: 

https://github.com/gtrichard/esflu_wg2_phylodynamics/blob/main/dataset/BEAST%20continuous%20results/H1avN2_France_2020-2022.HA.mafft.cauchy_50m.mcctree.txt

![treeannotator](https://github.com/user-attachments/assets/aab28640-fe4a-4377-8f55-855d75591f8e)

**Note that in the example above, the wiggle doesn't converge enough and the ESS is too low (although the actual data set ESS is 284), the MCMC chain length should thus be longer.**

***

6. Exit TreeAnnotator once the mcctree computation is finished.

![beast_treeannotator_exit](https://github.com/user-attachments/assets/c0150cef-9e0b-416d-b8e1-67b1fe830454)

***

7. Open the mccTree with FigTree to be sure that everything is fine with your phylogeny.

![figtree_time](https://github.com/user-attachments/assets/74e7d81e-4a19-4fe5-aa0e-95d741c545a1)


## EvoLaps

8. Visit the EvoLaps webpage. It is recommended to use Google Chrome (Firefox seems to have display issues): https://www.evolaps.org/evolaps42/index.html

![image](https://github.com/user-attachments/assets/2f6c7010-acbe-4fa6-a769-f1444d33f6b1)

***

9. Click the top right button, load the mcctree.txt file and click the small blue arrow button.

![evolaps_loading](https://github.com/user-attachments/assets/fac0cd3a-8802-4f6c-aa5f-6e49b714cba5)

***

10. Start analysing the phylogeographic data using the different panels (Paths, Transitions...). The Paths panel can be configured to show the phylogenetic links between the samples locations, and color these links depending on the time. Specific cases can be investigated by clicking the map or the phylogenetic tree.

![image](https://github.com/user-attachments/assets/ce0e3337-757e-467b-82df-8f40b4a46674)

***

11. The transitions panel can be used to display a video of the virus spread across time and space.

![evolaps_transitions](https://github.com/user-attachments/assets/999cb2a8-7334-44cd-a99f-2d9428f3100e)

***

12. The Map panel can be used to customize the map background. Additional data can also be loaded and displayed on the map (not provided here).
![image](https://github.com/user-attachments/assets/3cd26225-9e02-4860-83f2-68888b5ef7dd)

***

13. The Tree panel can be used to customise the display of the phylogenetic tree, for instance to make the tree time scaled by using the most recent sampling date.

![image](https://github.com/user-attachments/assets/94754e62-52fd-4be7-8dba-ef97cf82fc49)

***

14. The Library panel can display the migration distance plot, which represent the phylogeny across time (X) and space (Y) by measuring the spatial distance between the phylogenetic nodes.

![image](https://github.com/user-attachments/assets/d9e8a115-8e3f-4719-b65b-ed9851b785be)

***

15. Going back to the Transition panel, automatic clustering can be performed across time, space and phylogenetic data.


![evolaps_clustering](https://github.com/user-attachments/assets/4bebaf2c-be27-4692-a381-70ea97b6f2f8)

*** 

16. Integrative and interactive phylogeographic visualisations can be obtained.

![image](https://github.com/user-attachments/assets/a5ca70c4-db38-4019-93f0-9510c2320385)
