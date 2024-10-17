Once BEAST is running or after it has finished, it's possible to check on how the analysis has progressed. The example outputs for this section can be found in `dataset/BEAST model selection` within the training repo:


Log files to use in Tracer:
- https://github.com/gtrichard/esflu_wg2_phylodynamics/blob/main/dataset/BEAST%20model%20selection/H1avN2_HA_srd06_sc_cs_50m.log.txt
- https://github.com/gtrichard/esflu_wg2_phylodynamics/blob/main/dataset/BEAST%20model%20selection/H1avN2_HA_srd06_sc_skyride_50m.log.txt
- https://github.com/gtrichard/esflu_wg2_phylodynamics/blob/main/dataset/BEAST%20model%20selection/H1avN2_HA_srd06_ur_cs_50m.log.txt
- https://github.com/gtrichard/esflu_wg2_phylodynamics/blob/main/dataset/BEAST%20model%20selection/H1avN2_HA_srd06_ur_skyride_50m.log.txt


MLE results file to open with a text editor:
- https://github.com/gtrichard/esflu_wg2_phylodynamics/blob/main/dataset/BEAST%20model%20selection/H1avN2_HA_srd06_sc_cs_50m.mle.result.log.txt
- https://github.com/gtrichard/esflu_wg2_phylodynamics/blob/main/dataset/BEAST%20model%20selection/H1avN2_HA_srd06_sc_skyride_50m.mle.result.log.txt
- https://github.com/gtrichard/esflu_wg2_phylodynamics/blob/main/dataset/BEAST%20model%20selection/H1avN2_HA_srd06_ur_cs_50m.mle.result.log.txt
- https://github.com/gtrichard/esflu_wg2_phylodynamics/blob/main/dataset/BEAST%20model%20selection/H1avN2_HA_srd06_ur_skyride_50m.mle.result.log.txt

# Load the log files into Tracer

1. Open Tracer and then drag-and-drop the log files from each of the BEAST runs into the window. Once the files have loaded, they will appear in the top left-hand corner and you can select which to view. 

Initially, you will be in the **Estimates** tab where you can see different summary statistics (mean, standard deviation, variance, median etc.) for the analysis that has been performed.

![Tracer_1](https://github.com/user-attachments/assets/3a253536-1d64-49fb-9f6b-502826b92c4b)

# Evaluate the traces

2. Click on the **Trace** button and you will see a trace of the different states that were determined during the analysis. The **burn-in** or the number of samples that will be discarded from the beginning of the run will be in grey, whilst the remaining states used in the analysis will be in blue. The number of states discarded as burn-in is listed in the top left-hand corner where the different trace files are listed. The burn-in should be **at least 10% of the total number of states** however, this may need to be increased for certain runs depending on the results. To adjust the burnin, click on the burnin value in the top left-hand corner and change to the desired value.

![Tracer_2](https://github.com/user-attachments/assets/415b381f-1918-4d51-bc9d-72bafee22148)

3. A suitable trace resembles a **caterpillar** where the trace runs horizontally across the middle of the window with equal distribution around a central value. All of the traces in this example are ok, except maybe `H1avN2_HA_srd06_ur_skyride_50m.log.txt` where the trace does not fluctuate evenly as the number of states increases. 

![Tracer_3](https://github.com/user-attachments/assets/94e17a48-0109-4682-85e9-1c07d7fae018)

If you see a trace that keeps on increasing throughout the run, this would suggest that the analysis has not converged and longer runs are required.

# Check the trace statistics

4. On the left-hand side of the Tracer window there is a box containing the summary statistics of the different variable traces produced by the analysis. The different columns denote the **Statistic**, the **Mean** value of that statistic, the **Effective Sampling Size (ESS)** which is a measure of the number of states sampled and the statistic **Type**. The ESS column is particularly important and the values should be **greater than 200**. When the ESS value for a statistic is less than 100 the font colour will be red, and ESS values of 100-200 will have an orange font colour. Low ESS values will tend to have poor traces and vice versa. 

![Tracer_4](https://github.com/user-attachments/assets/59f89231-a82f-4fcd-9b55-5a1e99bac46d)

5. The statistics **joint**, **prior**, **likelihood**, **treeModel.rootHeight**, **age(root)** and **treeLength** are common to all models and should have good traces and ESS values for selection.

![Tracer_5](https://github.com/user-attachments/assets/a4f41bd9-0d45-4a52-aca4-d85e78cd6b6b)

6. The **age(Root)** is important and should be similar regardless of the variables selected in the model, and should be reasonable to the data within the alignment (e.g., if all your data is from the years 2020 to 2024, then an age(root) value of 2019 would be reasonable, but 1980 may not be). If the model really doesn't suit the data, the age(root) estimate will be significantly divergent. You can compare the different statistics by selecting the different trace files and then clicking on the **Estimates** tab. In this example, trace file 3, (`H1avN2_HA_srd06_ur_cs_50m.log.txt`), is lower than the other three trace files with a much greater standard deviation, but all of the values are around 2018-2019.

![Tracer_6](https://github.com/user-attachments/assets/39c3c79e-525f-4fe6-8eee-f40dac376987)

# Evaluate which model is best

7. If you want to see which is the best model for your data before the BEAST and MLE analyses have been completed, you can do this in Tracer also. Click on the **likelihood** statistic in the **Traces** panel. 

In this example, trace files 3 and 4 have a value closer to zero than trace files 1 and 2 (the y-axis is inverted so the values closest to 0 are towards the top). Both of these trace files were generated using the **uncorrelated relaxed clock**, suggesting this is the most appropriate clock model to use for this dataset. If you look at the mean likelihood values in the Summary Statistic window for trace files 3 and 4, you'll see these are very similar (-5923.5505 for trace file 3, and  -5922.1707) for trace file 4). These likelihood values are actually log MLE values, which means that if you subtract one from the other, the difference is a Bayes Factor (-5922.1707 - -5923.5505 = 1.38 so the Bayes Factor is 1.38). [Bayes Factors](https://en.wikipedia.org/wiki/Bayes_factor) are a ratio of two competing statistical models and can be used to quantify the support for one model over another. The larger the Bayes Factor the greater the support for that model. Based on this trace file 4, generated using the **uncorrelated relaxed clock** and the **skyride** tree prior best suited the data and should be selected.

![Tracer_7](https://github.com/user-attachments/assets/e65ffe7c-6ed1-4da1-ac79-c700d9730dc5)

8. Due to the way that Tracer calculates the likelihood values from the log files, there can be errors. **It is best practice to assess the models using the outputs of the MLE analysis stored in the *.mle.result.txt file**. Open this file and you will see the values for the **path-sampling (PS)** MLE analysis and then the **stepping-stone sampling (SS)** MLE analysis, with the final value for each denoted on a separate line.

![MLE_check](https://github.com/user-attachments/assets/c1074171-4ab6-4177-ab63-ed16e6a06869)

9. If you take each of the PS and SS values for the four runs you will get these results:

|Trace File|PS MLE Value|SS MLE Value|
|:--------:|:----------:|:----------:|
|H1avN2_HA_srd06_sc_cs_50m|-6515.083966004753|-6518.011914069483|
|H1avN2_HA_srd06_sc_skyride_50m|-6522.1673886323315|-6526.400012317572|
|H1avN2_HA_srd06_ur_cs_50m|-6505.646785619718|-6505.646785619718|
|H1avN2_HA_srd06_ur_skyride_50m|-6518.71854038896|-6522.108173115917|

The traces with the PS and SS MLE values closest to 0 are `H1avN2_HA_srd06_ur_cs_50m` and `H1avN2_HA_srd06_sc_cs_50m`. Both trace files used the **Constant size** tree prior but different clock models. Looking at the Bayes Factors between these two traces, they are **9.4** and **12.4** for the PS and SS analyses, respectively in favour of the **Uncorrelated Relaxed Clock with the Constant Size tree prior** which should then be taken forward.

As there can be differences between different BEAST runs using the same XML file, it is advisable to run multiple (at least two) runs of the selected analysis and combine the output files. This can also be useful if you are getting lower ESS values even with relatively long chain lengths (greater than or equal to 200 million chains).

**NOTE:** If you are comparing Symmetric and Assymmetric models for discrete traits this can be done in the same way described above.










