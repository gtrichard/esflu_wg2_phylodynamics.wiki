In this part, we will use BEAUTi to make XML files that will be run in BEAST to select the appropriate models based on the dataset. This is an important step in any phylodynamic analysis as using the wrong model can not only lead to unnecessarily long computational times, but also lead to inaccurate results.

# Import the sequence alignment

1. Open BEAUti.

![BEAUTi_open](https://github.com/user-attachments/assets/48e4780c-ed2a-46e0-bfe6-c6d2321c796a)

2. Drag-and-drop the fasta file containing the aligned sequences into the BEAUTi window. Alternatively, use File --> Open and select the fasta file. For this example, the file [`dataset/FASTA timescale/H1avN2_France_2020-2022.HA.mafft.fasta`](https://github.com/gtrichard/esflu_wg2_phylodynamics/blob/main/dataset/FASTA%20timescale/H1avN2_France_2020-2022.HA.mafft.fasta) has been used. The fasta file will then be listed under the **Partitions** tab, and you can see the filename, the number of taxa and sites as well as the data type.

![BEAUti_load_alignment](https://github.com/user-attachments/assets/1d197ce9-4d99-4f2a-947d-ef0d4edd9f2f)

# Add tip dates

3. Click on the **Tips** tab and you will be able to see all of the headers for the sequences in the fasta file. 

![BEAUTi_Tips_Tab_1](https://github.com/user-attachments/assets/fb1206c9-91fc-4f14-ac2f-34b8e3d7aa47)

4. Initially, this tab will be greyed out. Click the button **Use tip dates** and then you will be able to interact with this tab. 

![BEAUTi_Tips_Tab_2](https://github.com/user-attachments/assets/1db68f1f-0ae9-481b-921e-a0db1a5a13b2)

5. At first, the **Date**, **Uncertainty** and **Height** columns will contain **0.0** for each value. The headers for these sequences contain the date. These can be read using the **Parse Dates** button, which will open a window.

![BEAUTi_Tips_Tab_3](https://github.com/user-attachments/assets/30ff3f4d-91c1-45b1-aeac-8d7fc795c372)

6. The dates in the headers are in decimal format after the last underscore (e.g., A/sw/France/79-210235-4/2021_NE_79_2021.03888888889). To read these dates, change the **Order** drop-down to **last**, and the **Prefix** to **_**. Then, click the **Parse as a number** button, click the **Add the following value to each"** button and change the value to **0**.

![BEAUTi_Tips_Tab_4](https://github.com/user-attachments/assets/cf50066c-17b4-4bc2-954e-3bb37fafc673)

**NOTE:** Dates can be included in any format, but decimal or ISO (YYYY-MM-DD) is recommended. If ISO format was used here, we would not select the **Parse as a number** option, but choose instead **Parse calendar dates with variable precision**.

7. Click the **OK** button to return you to the tips tab and you will see that the **Date** column contains the decimal date, and the **Height** column also contains values. The height values are relative to the newest sequence in the dataset, in our case this is A/sw/France/49-230070-3/2022_NE_49_2022.99444444444.

![BEAUTi_Tips_Tab_5](https://github.com/user-attachments/assets/6e723636-f53a-4d56-97c5-fd24f149542e)

**NOTE:** If you use ISO dates, these can be incomplete (e.g., YYYY or YYYY-MM and not YYYY-MM-DD). BEAUTi can account for this using the **Uncertainty** value, select **Tip date sampling** as **Sampling uniformly from precision** and then repeat Steps 6 and 7 to update this.

# Set the Site Model

8. Click on the **Sites** tab. This is where we can include what DNA substitution we want to use. For influenza A sequence data the **Shapiro, Rambaut and Drummond 2006 (SRD06)** preset model can be used. This sets the following parameters:
* Substitution Model: HKY
* Base frequencies: Estimated
* Site Heterogeneity Model: Gamma
* Number of Gamma Categories: 4
* Partition into codon positions: 2 partitions: positions (1+2),3
* Unlink substitution rate parameters across codon positions
* Unlink rate heterogeneity model across codon positions

![BEAUTi_Sites_Tab_SRD06](https://github.com/user-attachments/assets/b129e81b-6cfa-46fe-ae8d-70f8c29a4be4)

If you are not using influenza A data, then the substitution model should be assessed but can be inferred using other tools e.g., IQ-Tree or JModelTest.

# Set the Clock Model

9. Click the **Clocks** tab. Here we can specify what clock model we want to use. Using the correct clock model for your dataset is crucial in ensuring the analyses are accurate. As such, this is one of the variables we will test as part of the model selection. We will compare the **Strict clock** and the **Uncorrelated relaxed clock with Lognormal distribution** models.

![BEAUTi_Clocks_Tab](https://github.com/user-attachments/assets/eff6fc6b-1d9d-4923-8090-25ae8e7784c2)

# Set the Tree Prior

10. Click on the **Trees** tab. Here we can select the **Tree Prior** we want to use. As with the clock model, this is an important variable in the analyses and which tree prior is best for the dataset will be assessed as part of the model selection. We will compare **Coalescent: Constant Size** and **Coalescent: GMRF Bayesian Skyride** priors. The **Constant size** tree prior assumes that the population size (or the number of sequences) remained constant throughout the time period that the sequences cover, whilst the **GMRF Bayesian Skyride** tree prior does not make this assumption and can be used to illustrate how the population changes over time. We will leave the **Tree Model** as **Random starting tree**.

![BEAUTi_Trees_Tab](https://github.com/user-attachments/assets/444b433a-5cd6-40f0-a670-4ba9ab3efd71)

# Set the Chain Length and MLE Analysis

11. Click on the **MCMC** tab. Here we can set the length of the analysis or **chain** and how often we want to sample or **log** the outputs.  Set the **Length of chain:** to **50,000,000** and **Log parameters every:** to **20,000**. It is good practice to include the site model, clock model, tree prior and the length of the chain in the **File name stem** so that it is easy to keep track of the different files. This analysis has used the srd06 site model (srd06), with a strict clock (or sc), a constant size (or cs) tree prior, and 50,000,000 (50m) chains, so we have included **srd06_sc_cs_50m** in the file name stem. Select the **Add .txt suffix** option as well.

![BEAUTi_MCMC_Tab_1](https://github.com/user-attachments/assets/88419619-3bf0-42a7-b14d-7bafcdb1b33e)

**NOTE:** The length of the chain needs to be long enough for the variables within the analysis to converge (we will cover this later in the training) but the longer the length of the chain the longer the analysis will take to run so a compromise needs to be made. As a first assessment 50,000,000 million chains will be sufficient and can be adjusted as needed. Also, regarding the sampling of the analysis, sampling too much will create unnecesssarily large log files which it will be difficult to evaluate later on, whilst sampling too little may mean the analysis does not complete. As a general rule, you want at least 10,000 trees at the end, therefore if you are running 50,000,000 chains you should log every 5,000 chains (we've increased this to 20,000 here for illustrative purposes).

12. In the **MCMC** tab you can also setup the **Marginal likelihood estimation (MLE)** testing, which is required to compare the different models (e.g., different clock models or tree priors) that you are assessing as part of the model testing. To set this up, click on the **Marginal likelihood estimation (MLE):** drop-down and select **path sampling/stepping-stone sampling** option. Then click the **Settings** button.

![BEAUTi_MCMC_Tab_2](https://github.com/user-attachments/assets/a9946fc7-99d3-4168-b6d3-f6511d17dfa6)

13. Set the **Number of path steps:** to **50**, and **Log likelihood every:** to **500**. Leave the **Length of chains:** as **1,000,000**. Click **OK** to return to the **MCMC** tab.

![BEAUTi_MLE_Tab_3](https://github.com/user-attachments/assets/012a1383-1043-4812-8857-c5106fd1b1c0)

# _[Optional - Discrete Trait Analysis]_

14. _[Optional - Discrete Trait Analysis]_ If you want to perform **discrete trait analyses** there are additional parameters to test. Firstly, we need to import the traits that we want to analyse. Click on the **Traits** tab. This is where we can add the associated metadata for the trait we want to analyse. The trait can be **any discrete factor (e.g., country, region, host, taxonomic order)**, but analysis of continuous traits (e.g., longitude and latitude) requires a different setup. 

![BEAUTi_add_traits_1](https://github.com/user-attachments/assets/42f163ab-40b6-4d49-a6b5-e0e23e861008)

15. _[Optional - Discrete Trait Analysis]_ There are two ways to import the traits. One method is to use the **Import Traits...** button, where you can load the traits from a **tab-delimited** text file. 

However, here the **farm type** abbreviation (e.g., NE, NPS) and **compartment number** (e.g., 44, 56, which correspond to the France counties) have been included in the sequence headers and separated by underscores (e.g., A/sw/France/49-230070-3/2022_NE_49_2022.99444444444). We will be using the **compartment number** which is present in the **third field** with underscore delimiters. To add these as traits, click **Add trait**, this brings up a window, change the **Name** from **Untitled** to **compartment_number**, leave the **Type** as **discrete** and click **OK**. You will see that the headers have been imported under the **Taxon** column header and in the left-hand panel, you will see the **Trait** **compartment_number** and the **Type** **discrete** and click **OK**. You will see that the values are now set to the compartment_number contained in the taxon header.

![BEAUTi_add_traits_2](https://github.com/user-attachments/assets/be3b3d78-09bc-45a3-b022-c21e37ba6f3a)

16. _[Optional - Discrete Trait Analysis]_ To import the trait, click **Guess trait values**. This will bring up a window where we can select the order of the traits in the header and the appropriate delimiter. Set the **Defined by its order** to **third** and **with delimiter** as **_** and click **OK**.

![BEAUTi_add_traits_3](https://github.com/user-attachments/assets/38279faf-0e53-4a1f-ae4a-40f7f71656a6)

17. _[Optional - Discrete Trait Analysis]_ You can now see that the compartment_number from the taxon header has been added to the **Value** column. 

![BEAUTi_add_Traits_4](https://github.com/user-attachments/assets/e14d7da3-aedd-4f8f-8486-5f1d99156518)

18. _[Optional - Discrete Trait Analysis]_ Click on the **Partitions** tab and you will see an additional partition, **compartment_number** in the **Partition Name** column under the alignment. The **Data Type** for this partition should also be set to **discrete**.

![BEAUTi_add_traits_5](https://github.com/user-attachments/assets/97871877-f8e5-4295-9feb-8af5533dfa3f)

19. _[Optional - Discrete Trait Analysis]_ For discrete traits you then have to set the appropriate **site and clock models**. Click on the **Sites** tab, and then in the left-hand panel select **compartment_number**. You will see that the option available have changed. For discrete traits, the **Discrete Trait Substitution Model** can either be **Symmetric**, whereby the transitions between two states only go in one direction, or **Assymetric**, where the transition can occur in both directions independently. As a general rule of thumb, the Symmetric models must be avoided, especially when considering Bayes Factors, as only Bayes Factors for one direction will be computed, based on the alphabetical order of the levels within the discrete trait. Also, check the box to **Infer social network with BSSVS**. 

![BEAUTi_add_traits_6](https://github.com/user-attachments/assets/90047e09-24d1-4529-93a4-19322bc65b58)

20. _[Optional - Discrete Trait Analysis]_ Click on the **Clocks** tab, and then select the **compartment_number** in the left-hand panel. The default clock model will be a **Strict clock** and this can be kept. 

![BEAUTi_add_traits_7](https://github.com/user-attachments/assets/dd8ccd9a-dae2-4139-80ac-fbba40d7389b)

21. _[Optional - Discrete Trait Analysis]_ Click on the **MCMC** tab and update the **File name stem** to include the site model used for the discrete trait e.g., _symm_ for symmetric site model and _asym_ for an asymmetric site model.

![BEAUTi_add_traits_8](https://github.com/user-attachments/assets/b8b173a8-5817-4312-ac47-19265dadd3c4)

# Save the XML files

22. We're now ready to save this so we can run it in BEAST. Click the **Generate BEAST File...**, this will bring up a window showing the **Unchanged Default Priors**. We don't need to alter any of these, so click **Continue**.


![BEAUTi_MCMC_UnchangedPriors](https://github.com/user-attachments/assets/ecb364ab-5fc6-41eb-9e13-5c29b912c1e7)

21. Select the location you want to save the file and click **Save**. 

![BEAUTi_Save](https://github.com/user-attachments/assets/d456e602-7df7-4519-8594-401878592f6a)

You need to save a file for each parameter you are assessing as part of the model testing. We are testing two clock models (Strict and Uncorrelated relaxed clock) and two tree priors (Constant Size and GMRF Bayesian Skyride), therefore we will make four xml files:
* Strict clock with Constant Size
* Strict clock with GMRF Bayesian Skyride
* Uncorrelated relaxed clock with Constant Size
* Uncorrelated relaxed clock with GMRF Bayesian Skyride
* _If perform discrete trait analyses there will also be a Symmetric and Assymetric site model for each of these as well_

Once you have made these files you are ready to start running the analyses in BEAST.












