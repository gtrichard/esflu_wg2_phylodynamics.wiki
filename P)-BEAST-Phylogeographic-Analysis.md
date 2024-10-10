## Making the XML file with BEAUti

1. Import the fasta file, set the tips date, create two new traits (one for the lattitude and one for the longitude). Select the two traits and create new partition from these traits.

![beast_continuous_import](https://github.com/user-attachments/assets/7abdbe61-fd06-4f07-84ae-5418943c6103)

2. Select the models and tick that the bivariate trait is corresponding to lattitude and longitude.

![beast_continuous_model](https://github.com/user-attachments/assets/25372f4b-5637-46c3-b67c-8f01315b9db2)

3. If several samples have the exact same location, it is recommended to tick the jittered option, as otherwise, errors will happen during the BEAST run:

![same_locations_sampled_error](https://github.com/user-attachments/assets/7eb92566-cc07-43db-9c84-f5cb1344ddb1)


## BEAST

4. Run with beast. 

5. After verifying that the chosen model is adequate with Tracer, open TreeAnnotator, select the .trees.txt file with and generate the MCC tree. You can download an example continuous analysis resulting mcc tree here: https://github.com/gtrichard/esflu_wg2_phylodynamics/blob/main/dataset/BEAST%20continuous%20result%20example/H1avN2_France_2020-2022.HA.mafft_sc_cs_cauchy_50m.mcctree.txt

## EvoLaps

6. Visit the EvoLaps webpage: https://www.evolaps.org/evolaps42/index.html

7. Click the button, load the mcctree.txt file and click the small arrow.

8. Start analysing the phylogeographic data.

