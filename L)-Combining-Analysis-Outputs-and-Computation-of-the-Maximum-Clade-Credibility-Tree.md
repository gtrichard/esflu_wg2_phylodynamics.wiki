Once you have generated the BEAST output files, we need to combine them and remove the burnin using the **LogCombiner** tool before we compute the Maximum Clade Credibility (MCC) us **TreeAnnotator**.

- BEAST trees file (necessary for the MCC tree computation): https://github.com/gtrichard/esflu_wg2_phylodynamics/blob/main/dataset/BEAST%20model%20selection/H1avN2_HA_srd06_ur_cs_50m_run2.trees.txt

# _[Optional]_ Combine output files using LogCombiner

1. Open LogCombiner and drag-and-drop the two *.log.txt files into the window. For the purposes of this tutorial, a second copy of the `H1avN2_HA_srd06_ur_cs_50m` has been created with the **_run2** ending.

![LogCombiner_1](https://github.com/user-attachments/assets/5d8f975e-c78b-444a-9060-037ea17f1fe4)

2. You can then specify the number of states to remove in the **Burnin** column. The burnin for states should be **at least 10% of the total number of states used**. In this case, the run was 50,000,000, so the burnin would be 5,000,000.

![LogCombiner_2](https://github.com/user-attachments/assets/2151d4a1-ee98-41bd-8511-8321bfd54d09)

3. Then click the **Choose File...*** button at the bottom of the window, select the directory and name of the output file and click the **Save** button. For this example we've used the name **Combined.log.txt**.

![LogCombiner_3](https://github.com/user-attachments/assets/4ccc6e7c-b155-4b94-bb0f-38a5c591e021)

4. The click **Run** and the file will be available in the selected directory.

![LogCombiner_4](https://github.com/user-attachments/assets/ebfda0b8-85d0-45aa-a0f0-71918eef2906)

5. To combine ***.trees** files, open LogCombiner, then select **Trees** from the **File Type** drop-down menu. The process is then the same as for the log files although to calculate the number of trees to remove as burnin calculate: **(chain length ÷ log every value) * burnin**. For our example this would be: **(50,000,000 ÷ 20,000) * 0.1 = 250**.

# Compute Maximum Clade Credibility (MCC) Tree

1. Open TreeAnnotator, next to the **Input Tree File:** section, click the **Choose File...** button. Select the ***.trees.txt** file you wish to use, in this instance we have selected the `dataset/BEAST Model Selection/H1avN2_HA_srd06_ur_cs_50m.trees.txt` file. Click the **Open** button.

![TreeAnnotator_1](https://github.com/user-attachments/assets/3f03a71b-31a4-401e-ad7a-a7f66719e593)

2. Make sure that the **Specify the burnin as the number of states** option is selected and change the **Burnin (as states)** to **10% of the total chains in the analysis** which is **5,000,000** in this example. 

![TreeAnnotator_2](https://github.com/user-attachments/assets/722f0f20-8fd2-49ba-bec2-692966e80f84)

**NOTE:** If you combined tree files and removed the burnin using LogCombiner as above this step is not necessary. 

3. Next to the **Output Tree File:** section, click the **Choose File...** button. Select the directory and name for the output file, we have used **MCC.tree.txt** for this example, and click **Save**. 

![TreeAnnotator_3](https://github.com/user-attachments/assets/1bf8059d-ca7c-4563-9275-c2b9bbd636d0)

4. Now click the **Run** button. TreeAnnotator will then compute the MCC tree for your analysis. 

![TreeAnnotator_4](https://github.com/user-attachments/assets/d16a46c6-469f-4d80-b9bf-945c021e8465)

The final output tree is then ready to be viewed and annotated in FigTree.




