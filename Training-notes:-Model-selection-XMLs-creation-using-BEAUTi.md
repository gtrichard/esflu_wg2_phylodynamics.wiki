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







