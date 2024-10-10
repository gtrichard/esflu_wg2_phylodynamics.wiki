## GMRF Skyride population simulation

1. Use BEAUTi to generate BEAST XMLs and select the `Coalescent: Skyride` model then run said XML with BEAST (this is an example, no need to do it).

![image](https://github.com/user-attachments/assets/d38278e0-1253-44e8-adf5-db47ff02c109)

2. Once the BEAST run is finished, the `.log.txt` file and the `.trees.txt` will be visible. Download example files from this zip and extract them. These are similar data to the one used in the training (swIAV H1avN2 from France) run with a strict clock, skyride coalescent model:

![image](https://github.com/user-attachments/assets/ef8cf267-143e-411a-922b-c467b4374146)

https://github.com/gtrichard/esflu_wg2_phylodynamics/blob/main/dataset/BEAST%20Skyride/HA.1C.2.4_ns.srd06_sc_sr_50m.zip

3. Open Tracer and import the `HA.1C.2.4_ns.srd06_sc_sr_50m.log.txt`. Then click `Analysis > GMRF Skyride Reconstruction`. Under Trees log file, click browse and select the `HA.1C.2.4_ns.srd06_sc_sr_50m.trees.txt` file. Indicate the Age of youngest tip, which is `2022.9944444`. Click OK.

![GMRF_skyride](https://github.com/user-attachments/assets/aadb61d9-45f1-42e1-96cc-8b97d0699a8f)

4. After the analysis is done, a plot will be made, reprensenting the viral population dynamics across time, starting from the tree root up to the youngest branch tip. The analysed virus was introduced from another country to France and was detected during its epizootic phase and later during a maintenance phase, the GMRF Skyride Reconstruction graphic fits such a narrative.

![skyride_population](https://github.com/user-attachments/assets/e718292c-74e8-40af-b123-f2eebf45b7a0)

5. The underlying data can be exported to a table to create graphics using excel or R:

![image](https://github.com/user-attachments/assets/f0ceb123-69e6-470d-aeff-ebc0be3af613)


## Markov Jumps


## Markov Rewards


## Bayes Factors