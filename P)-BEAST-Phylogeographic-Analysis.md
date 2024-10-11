## Making the XML file with BEAUti

0. This step is assuming that you already know how to use BEAUti to generate BEAST XML files: https://github.com/gtrichard/esflu_wg2_phylodynamics/wiki/I)-Model-selection-XMLs-creation-using-BEAUTi)

1. Open BEAUti. Import the fasta file, set the tips date, create two new traits (one for the lattitude and one for the longitude). Select the two traits by holding the `Shift` key and create a new partition from these two traits.

![beast_continuous_import](https://github.com/user-attachments/assets/7abdbe61-fd06-4f07-84ae-5418943c6103)

2. Select the models and tick that the bivariate trait is corresponding to lattitude and longitude.

![beast_continuous_model](https://github.com/user-attachments/assets/25372f4b-5637-46c3-b67c-8f01315b9db2)

3. If several samples have the exact same location, it is recommended to tick the jittered option, as otherwise, errors will happen during the BEAST run:

![same_locations_sampled_error](https://github.com/user-attachments/assets/7eb92566-cc07-43db-9c84-f5cb1344ddb1)


## BEAST

4. Run the XML with BEAST (follow the details in this chapter of the training: https://github.com/gtrichard/esflu_wg2_phylodynamics/wiki/J)-Phylogenetic-tree-computation-with-BEAST-(mock)

5. After verifying that the chosen model is adequate with Tracer (https://github.com/gtrichard/esflu_wg2_phylodynamics/wiki/K)-Determination-of-the-most-appropriate-Model-using-Tracer:-a-tale-of-caterpillar,-wiggles-and-MLE.), open TreeAnnotator, select the .trees.txt file with and generate the MCC tree. You can download an example continuous analysis resulting mcc tree here: https://github.com/gtrichard/esflu_wg2_phylodynamics/blob/main/dataset/BEAST%20continuous%20result%20example/H1avN2_France_2020-2022.HA.mafft_sc_cs_cauchy_50m.mcctree.txt. The provided files coordinates are jittered by a wide margin to protect the original location of the samples.

![beast_treeannotator](https://github.com/user-attachments/assets/90f31ba3-0fc7-4564-b232-9f5e600d71cc)

6. Exit TreeAnnotator once the mcctree computation is finished.

![beast_treeannotator_exit](https://github.com/user-attachments/assets/c0150cef-9e0b-416d-b8e1-67b1fe830454)

7. Open the mccTree with FigTree to be sure that everything is fine with your phylogeny.

![figtree_time](https://github.com/user-attachments/assets/74e7d81e-4a19-4fe5-aa0e-95d741c545a1)


## EvoLaps

8. Visit the EvoLaps webpage: https://www.evolaps.org/evolaps42/index.html

![image](https://github.com/user-attachments/assets/2f6c7010-acbe-4fa6-a769-f1444d33f6b1)


9. Click the top right button, load the mcctree.txt file and click the small blue arrow button.

![evolaps_loading](https://github.com/user-attachments/assets/1636deec-1289-44dc-8795-720fdd13ee3b)


10. Start analysing the phylogeographic data using the different panels (Paths, Transitions...)

![image](https://github.com/user-attachments/assets/ddd21e12-bd5f-4286-bf5a-89182b5c3460)

![evolaps_spread](https://github.com/user-attachments/assets/16d2727c-b19d-4ee6-94e9-a2ca4cf68eb7)

![image](https://github.com/user-attachments/assets/d722932a-c41c-44d6-b39f-e7eee7633e7d)

![evolaps_links](https://github.com/user-attachments/assets/13ca3747-c1fc-4657-bd42-53ca6a72f8f5)
