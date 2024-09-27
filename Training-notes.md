## Model selection XMLs creation using BEAUTi

In this part, we will use BEAUTi to make XML files that will be run in BEAST to select the appropriate models based on the dataset.

1. Open BEAUti.

![BEAUTi_open](https://github.com/user-attachments/assets/48e4780c-ed2a-46e0-bfe6-c6d2321c796a)

2. Drag-and-drop the fasta file containing the aligned sequences into the BEAUTi window. Alternatively, use File --> Open and select the fasta file. For this example, the file `dataset/FASTA aligned/H1avN2_France_2020-2022.HA.mafft.fasta` has been used. The fasta file will then be listed under the **Partitions** tab, and you can see the filename, the number of taxa and sites as well as the data type.

![BEAUTi_fasta_loaded](https://github.com/user-attachments/assets/070ba7d2-ad06-4806-bcfc-ede36b97abd5)

3. Click on the **Tips** tab and you will be able to see all of the headers for the sequences in the fasta file. 

![BEAUTi_Tips_Tab_1](https://github.com/user-attachments/assets/fb1206c9-91fc-4f14-ac2f-34b8e3d7aa47)

4. Initially, this tab will be greyed out. Click the button **Use tip dates** and then you will be able to interact with this tab. 

![BEAUTi_Tips_Tab_2](https://github.com/user-attachments/assets/5ae61e08-6e76-4018-afa1-c70695762810)

5. At first, the **Date**,  **Uncertainty** and **Height** columns will contain **0.0** for each value. The headers for these sequences contain the date. These can be read using the **Parse Dates** button, which will open a window.

![BEAUTi_Tips_Tab_3](https://github.com/user-attachments/assets/484aa6ec-96b8-4f7a-b73f-3b2839e57dd2)

6. The dates in the headers are in decimal format after the last underscore (e.g., A/sw/France/79-210235-4/2021_NE_79_2021.03888888889). To read these dates, change the **Order** drop-down to **last**, and the **Prefix** to **_**. Then, click the **Parse as a number** button, click the **Add the following value to each"** button and change the value to **0**.

![BEAUTi_Tips_Tab_4](https://github.com/user-attachments/assets/cf50066c-17b4-4bc2-954e-3bb37fafc673)

**NOTE:** Dates can be included in any format, but decimal or ISO (YYYY-MM-DD) is recommended. If ISO format was used here, we would not select the **Parse as a number** option, but choose instead **Parse calendar dates with variable precision**.

7. Click the **OK** button to return you to the tips tab and you will see that the **Date** column contains the decimal date, and the **Height** column also contains values. The height values are relative to the newest sequence in the dataset, in our case this is A/sw/France/49-230070-3/2022_NE_49_2022.99444444444.

![BEAUTi_Tips_Tab_5](https://github.com/user-attachments/assets/6e723636-f53a-4d56-97c5-fd24f149542e)

**NOTE:** If you use ISO dates, these can be incomplete (e.g., YYYY or YYYY-MM and not YYYY-MM-DD). BEAUTi can account for this using the **Uncertainty** value, select **Tip date sampling** as **Sampling uniformly from precision** and then repeat Steps 6 and 7 to update this.

8. Click on the **Sites** tab. This is where we can include what DNA substitution we want to use. For influenza A sequence data the **Shapiro, Rambaut and Drummond 2006 (SRD06)** preset model can be used. This sets the following parameters:
* Substitution Model: HKY
* Base frequencies: Estimated
* Site Heterogeneity Model: Gamma
* Number of Gamma Categories: 4
* Partition into codon positions: 2 partitions: positions (1+2),3

![BEAUTi_Sites_Tab_SRD06](https://github.com/user-attachments/assets/23bc4646-551c-497c-9a1e-fd3391046d48)

If you are not using influenza A data, then the substitution model should be assessed but can be inferred using other tools e.g., IQ-Tree or JModelTest.

9. Click the **Clocks** tab. Here we can specify what clock model we want to use. Using the correct clock model for your dataset is crucial in ensuring the analyses are accurate. As such, this is one of the variables we will test as part of the model selection. We will compare the **Strict clock** and the **Uncorrelated relaxed clock with Lognormal distribution** models.

![BEAUTi_Clocks_Tab](https://github.com/user-attachments/assets/90010d8e-9005-4114-a311-549de5a9fd95)

10. Click on the **Trees** tab. Here we can select the **Tree Prior** we want to use. As with the clock model, this is an important variable in the analyses and which tree prior is best for the dataset will be assessed as part of the model selection. We will compare **Coalescent: Constant Size** and **Coalescent: GMRF Bayesian Skyride** priors. The **Constant size** tree prior assume that the population size (or the number of sequences) remained constant throughout the time period which the sequences cover, whilst the **GMRF Bayesian Skyride** tree prior does not make this assumption and can be used to illustrate how the population changes over time. We will leave the **Tree Model** as **Random starting tree**.

![BEAUTi_Trees_Tab](https://github.com/user-attachments/assets/b0acce5a-4d1e-445a-9d1b-65a411767d6a)

11. Click on the **MCMC** tab. Here we can set the length of the analysis or **chain** and how often we want to sample or **log** the outputs.  Set the **Length of chain:** to **50,000,000** and **Log parameters every:** to **20,000**. Select the **Add .txt suffix** option as well. It is good practice to include the clock and tree prior variables in the **File name stem** so that it is easy to keep track of the different files. This analysis has used the strict clock (or sc) with a constant size (or cs) tree prior, so we have included **_sc_cs** in the file name stem.

![BEAUTi_MCMC_Tab](https://github.com/user-attachments/assets/7dc98861-e8ea-4a90-b45b-c816f72bfc65)

**NOTE:** The length of the chain needs to be long enough for the variables within the analysis to converge (we will cover this later in the training) but the longer the length of the chain the longer the analysis will take to run so a compromise needs to be made. As a first assessment 50,000,000 million chains will be sufficient and can be adjusted as needed. Also, regarding the sampling of the analysis, sampling too much will create unnecesssarily large log files which it will be difficult to evaluate later on, whilst sampling too little may mean the analysis does not complete. As a general rule, you want at least 10,000 trees at the end, therefore if you are running 50,000,000 chains you should log every 5,000 chains (we've increased this to 20,000 here for illustrative purposes).

12. In the **MCMC** tab you can also setup the **Marginal likelihood estimation (MLE)** testing, which is required to compare the different models (e.g., different clock models or tree priors) that you are assessing as part of the model testing. To set this up, click on the **Marginal likelihood estimation (MLE):** drop-down and select **path sampling/stepping-stone sampling** option.

![BEAUTi_MCMC_MLE](https://github.com/user-attachments/assets/76ec4880-08bf-4dfa-b60f-ff9fbfeb735e)

13. Now, click the **Settings** button and set the **Number of path steps:** to **50**, and **Log likelihood every:** to **500**. Leave the **Length of chains:** as **1,000,000**. Click **OK** to return to the **MCMC** tab.

![BEAUTi_MCMC_MLE2](https://github.com/user-attachments/assets/ef5860e0-e6af-4d4c-8f79-c65f44511198)

14. We're now ready to save this so we can run it in BEAST. Click the **Generate BEAST File...**, this will bring up a window showing the **Unchanged Default Priors**. We don't need to alter any of these, so click **Continue**.

![BEAUTi_MCMC_UnchangedPriors](https://github.com/user-attachments/assets/ecb364ab-5fc6-41eb-9e13-5c29b912c1e7)

15. Select the location you want to save the file and click **Save**. 

![BEAUTi_Save](https://github.com/user-attachments/assets/d456e602-7df7-4519-8594-401878592f6a)

You need to save a file for each parameter you are assessing as part of the model testing. We are testing two clock models (Strict and Uncorrelated relaxed clock) and two tree priors (Constant Size and GMRF Bayesian Skyride), therefore we will make four xml files:
* Strict clock with Constant Size
* Strict clock with GMRF Bayesian Skyride
* Uncorrelated relaxed clock with Constant Size
* Uncorrelated relaxed clock with GMRF Bayesian Skyride

Once you have made these files you are ready to start running the analyses in BEAST.

***

## Phylogenetic tree computation with BEAST (mock)

In this part, we will set up BEAST to run the XML files created in the previous section. BEAST can be run using either the graphical user interface (GUI) or the command line interface (CLI), but for this training, we will use the GUI.

1. Open BEAST. This will bring up a window where you can load the XML files and adjust the settings.

![BEAST](https://github.com/user-attachments/assets/f22dfbee-17a5-4d27-93a6-ab28c2b430a6)









