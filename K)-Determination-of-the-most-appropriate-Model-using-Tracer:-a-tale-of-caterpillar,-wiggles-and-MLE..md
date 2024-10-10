Once BEAST is running or after it has finished, it's possible to check on how the analysis has progressed. The example outputs for this section can be found in `dataset/BEAST model selection` within the training repo.

# Load the log files into Tracer

1. Open Tracer and then drag-and-drop the log files from each of the BEAST runs into the window. Once the files have loaded, they will appear in the top left-hand corner and you can select which to view. 

Initially, you will be in the **Estimates** tab where you can see different summary statistics (mean, standard deviation, variance, median etc.) for the analysis that has been performed.

![Tracer_1](https://github.com/user-attachments/assets/3a253536-1d64-49fb-9f6b-502826b92c4b)

2. Click on the **Trace** button and you will see a trace of the different states that were determined during the analysis. The **burn-in** or the number of samples that will be discarded from the beginning of the run will be in grey, whilst the remaining states used in the analysis will be in blue. The number of states discarded as burn-in is listed in the top left-hand corner where the different trace files are listed. The burn-in should be **at least 10% of the total number of states** however, this may need to be increased for certain runs depending on the results. To adjust the burnin, click on the burnin value in the top left-hand corner and change to the desired value.

![Tracer_2](https://github.com/user-attachments/assets/415b381f-1918-4d51-bc9d-72bafee22148)

3. A suitable trace looks like a **caterpillar** where the trace varies with equal distribution around a central value. All of the traces in this example are ok, except maybe that from `H1avN2_HA_srd06_ur_skyride_50m.log.txt` where the trace does not fluctuate evenly as the number of states increases. 






