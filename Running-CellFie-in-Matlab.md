## System Requirement
- [Cobra Toolbox](https://github.com/opencobra/cobratoolbox). Please follow carefully the Cobra Toolbox installation instructions. Note : the installation of the solvers is not necessary for running CellFie
- A matlab version newer than R2014b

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
Initialization of CellFie in matlab
```matlab
% matlab
cd <path to cellfie>
initCellFie
addpath(genpath(<path to cellfie>));
savepath
```
## Quick Start
Run in the code in matlab
```matlab
%matlab
% expression matrix: entrez ids x samples
load 'test/suite/dataTest.mat'
% number of samples (equal to the column number of the expression matrix
SampleNumber=3;

% reference genome (all listed in the test/suite)
ref='MT_recon_2_2_entrez.mat';

% type of thresholding method ('local' or 'global')
param.ThreshType='local';
% local threshold type ('minmaxmean', 'custom' or 'mean')
param.LocalThresholdType='minmaxmean';

% numerical cutoff ('value' or 'percent')
param.percentile_or_value='value';
% minimum cutoff (0-1000 for 'value', 0-1 'percent')
param.value_low=25;
% maximum cutoff (0-1000 for 'value', 0-1 'percent')
param.value_high=75;

[score, score_binary ,taskInfos, detailScoring]=CellFie(data,SampleNumber,ref,param);
```
