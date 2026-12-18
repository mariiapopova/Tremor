# Tremor
This is a tremor model repository for a PD tremor project.

To reproduce results in the Sadeghi et al. 2024: simulations need to be performed on Windows 64.

To get the healthy configuration my parameters are: DA=0.9 (line 557), weight TRN-VLa = 0.02 (line 690), weight TRN-VLp = 0.02 (line 700), weight TRN-TRN = 0.02 (line 710).

To get the PD configuration my parameters are: DA=0.1 (line 557), weight TRN-VLa = 0.02 (line 690), weight TRN-VLp = 0.02 (line 700), weight TRN-TRN = 0.02 (line 710)ю

\underline{Known issue:} discreapancy between macOS and Windows netpyne implementation when generating connectivity matrices results in different FRs in macOS.
