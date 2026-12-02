# mstate-calib
**Calibration assessment in multistate prediction models: a simulation study**
Code for simulations that evaluate the performance of different methods of assessing mean and moderate calibration.

### Reference
Rosetta L, Spreafico M, Fiocco M. Calibration assessment in multistate prediction models: a simulation study and clinical applications. *[Submitted]*

## Description
The simulation study aims to evaluate the performance of: 
-	Three methods that assess mean calibration: Aalen-Johansen, Binary Logistic Recalibration with Inverse Probability of Censoring Weights (BLR_IPCW) and Multinomial Logistic Recalibration with Inverse Probability of Censoring Weights (MLR-IPCW);
-	Three methods that assess moderate calibration: pseudo-values,BLR_IPCW and MLR-IPCW).
  
- Files (to be run in order):
  - `simulation_1.R` sets the parameters of the simulation and generates 1000 datasets containing 1000 subjects each.
  - ` simulation_2.R ` prepares three datasets of 1000000 subjects each with seven types of scenario: CS1, CS2, CS3, CS4, CS5, CS6, CS7.
  - `simulation_3.R ` prepares a dataset for each of the 7 censoring scenarios and  calculates three types of "predicted" transition probabilities: one set of perfectly calibrated and two sets of miscalibrated transition probabilities.  
  - ` simulation_4_mean.R `,  ` simulation_4_mean.slurm `run the assessment of mean calibration in the small sample simulation.
  - `simulation_5_moderate.R `,  ` simulation_5_moderate.slurm ` run the assessment of moderate calibration in the small sample simulation.
  - `simulation_6.R `, `simulation_6.slurm `  estimate the true calibration curves.
  - `simulation_7.R `, calculates and plot the bias in the estimtes of mean calibration.
  - `simulation_8.R `, produces calibration plots.
  
## Software
- R software.
- Packages: dplyr, ggplot2, mstate, calimsm, tidyr.


## Funding
This work is part of the [INDICATES project](https://sites.google.com/view/daspo/projects/indicates), *INDICATES: NDIvidualized loCAl Therapy for patients with Ewing Sarcoma: a new clinical prediction tool*, funded by KWF Kankerbestrijding [development research grant 2023-3; consortia project 15461].


