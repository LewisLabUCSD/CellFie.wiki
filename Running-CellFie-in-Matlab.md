## System Requirement
- [Cobra Toolbox](https://github.com/opencobra/cobratoolbox). Please follow carefully the Cobra Toolbox installation instructions. Note : the installation of the solvers is not necessary for running CellFie
- A Matlab version newer than R2014b

## Installation

Initialization of Cobra Toolbox in Matlab
```matlab
% matlab
cd <path to cobra>
initCobraToolbox
addpath(genpath(<path to cobra>));
savepath
```

Download CellFie in the bash 
```bash
# bash
git clone https://github.com/LewisLabUCSD/CellFie.git <desired path to cellfie>/CellFie
```
Initialization of CellFie in Matlab
```matlab
% matlab
cd <path to cellfie>
initCellFie
addpath(genpath(<path to cellfie>));
savepath
```
## Quick Start

```matlab
%% Load an example dataset (expression matrix: entrez ids x samples)
load 'test/suite/dataTest.mat'
%% Define the number of samples (equal to the column number of the expression matrix)
SampleNumber=3;

%% Define the reference genome-scale models you want to use (all listed in the test/suite)
ref='MT_recon_2_2_entrez.mat';

%% Define the type parameters of the method
param.ThreshType='local';
param.LocalThresholdType='minmaxmean';
param.percentile_or_value='percentile';
param.percentile_low=25;
param.percentile_high=75;

[score, score_binary ,taskInfos, detailScoring]=CellFie(data,SampleNumber,ref,param);
```
You should obtain the following results for the [score](https://github.com/LewisLabUCSD/CellFie/blob/master/test/suite/dataRecon22_local_minmaxmean_percentile.score.csv), the [score_binary](https://github.com/LewisLabUCSD/CellFie/blob/master/test/suite/dataRecon22_local_minmaxmean_percentile.score_binary.csv) and the [taskInfos](https://github.com/LewisLabUCSD/CellFie/blob/master/test/suite/dataRecon22_local_minmaxmean_percentile.taskInfo.csv)