# Tremor
This is a tremor model repository for a PD tremor project.

To reproduce results in the Sadeghi et al. 2024: simulations need to be performed on **Windows 64**. Please, build python environment using model.yml file. For simulations, please run model.py file.

To get the healthy configuration the parameters are: DA=0.9 (line 557), weight TRN-VLa = 0.02 (line 690), weight TRN-VLp = 0.02 (line 700), weight TRN-TRN = 0.02 (line 710).

To get the PD configuration the parameters are: DA=0.1 (line 557), weight TRN-VLa = 0.02 (line 690), weight TRN-VLp = 0.02 (line 700), weight TRN-TRN = 0.02 (line 710).

To get the tremor configuration the parameters are: DA=0.1 (line 557), weight TRN-VLa = 0.4 (line 690), weight TRN-VLp = 0.4 (line 700), weight TRN-TRN = 0.4 (line 710).

To get the tremor-OFF configuration the parameters are: DA=0.1 (line 557), weight TRN-VLa = 1.01 (line 690), weight TRN-VLp = 9.93 (line 700), weight TRN-TRN = 1.01 (line 710).

<u>Known issue:</u> discreapancy between macOS and Windows netpyne implementation when generating connectivity matrices results in different FRs in macOS.
