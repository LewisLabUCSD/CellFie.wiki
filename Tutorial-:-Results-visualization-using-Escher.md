:warning: This tutorial ONLY works for results generated using as reference the Human Recon.2.2 or the CHO cell model :warning:


Users may easily visualize their CellFie tasks using the [Escher webtool](https://escher.github.io/#/).  For this you will need:
- Reaction Activity Level - File containing the list of essential reactions and their associated scores for each sample 
- [Escher maps](https://github.com/LewisLabUCSD/CellFie/tree/master/Escher%20maps) for the CellFie tasks

## 1.	Extracting Reaction Activity Level from CellFie module results

One of the output of the CellFie module is a csv file named detailScoring. This file contains the Reaction Activity Level (i.e. the score of all essential reactions for each metabolic tasks) that can be overlaid on the Escher maps.

### 1.1	The detailScoring file
The detailScoring.csv file contains 8 columns for each sample with detailed information about the essential reaction scores:
- Column 1: sample ID
- Column 2: task ID
- Column 3: task score for this sample
- Column 4: binary task score for this sample
- Column 5: essential reaction associate with this task
- Column 6: expression score associated with the reaction listed in column 5
- Column 7: gene used to determine the expression of the reaction in column 5
- Column 8: original expression value of the gene listed in column 7

Information is concatenated horizontally therefore columns 9-16 will contain information for sample 2, columns 17-24 will contain information for sample 3, etc.
Example : this is the [detailScoring](https://github.com/LewisLabUCSD/CellFie/blob/master/test/suite/detailScoring.csv) file that you should obtain if you run the Cellfie module with the [test dataset](https://github.com/LewisLabUCSD/CellFie/blob/master/test/suite/dataTest.csv), the Human Recon2.2 as reference model and the default parameters (local + percentile + minmaxmean + 25 + 75)

### 1.2	Extracting Reaction Activity Level
The Reaction Activity Level corresponds to the essential reaction and expression score (the columns 5 and 6 of the detailScoring file). This information should be extracted as a separated CSV file for submission to Escher website. To do this, simply copy-paste the columns 5 and 6 of the detailScoring file into a new document. 
Example: this is the [Reaction Activity Level file](https://github.com/LewisLabUCSD/CellFie/blob/master/test/suite/EscherDataTest1.csv) that you should extract from the [detailScoring](https://github.com/LewisLabUCSD/CellFie/blob/master/test/suite/detailScoring.csv) file.

More information about Escher compatible data format can be found [here] (https://escher.readthedocs.io/en/latest/getting_started.html#loading-reaction-gene-and-metabolite-data)


## 2.	Visualizing on CellFie Escher maps

### 2.1 Launching a blank workspace in Escher  
When you open the [Escher website](https://escher.github.io/#/), you will see a launch page that looks like this:

<img src="https://github.com/LewisLabUCSD/CellFie/blob/master/Images/EscherTutorial/image1.png">

Select None for both Map and Model (you will be uploading your own CellFie maps and models later).  Then click Load map to open the Escher builder.

### 2.2 Loading the CellFie Escher map
We created 6 [CellFie Escher maps](https://github.com/LewisLabUCSD/CellFie/tree/master/Escher%20maps) that can be used to visualized various metabolic processes: 
- amino acid metabolism 
- carbohydrate metabolism
- energy & nucleotide metabolism
- glycan metabolism
- lipids metabolism
- vitamin & cofactor metabolism

:warning: These maps ONLY works for results generated using as reference the Human Recon.2.2 or the CHO cell model :warning:


Use the Map menu to load a process map:

<img src="https://github.com/LewisLabUCSD/CellFie/blob/master/Images/EscherTutorial/image2.png">
 

### 2.3 Loading the Reaction Activity Level file you want to visualize
Load the Reaction Activity Level file using the Data menu:
<img src="https://github.com/LewisLabUCSD/CellFie/blob/master/Images/EscherTutorial/image4.png">
 

Reaction scores are visualized by changing the color, thickness, and labels of reaction arrows.  The specific visual styles can be modified in the [Settings](https://escher.readthedocs.io/en/latest/getting_started.html#settings) menu.  When data is not present for a specific reaction, then the text label will read “nd” which means “no data.”

This is how the [carbohydrate metabolism map](https://github.com/LewisLabUCSD/CellFie/blob/master/Escher%20maps/Carbohydrates%20Metabolism.json) looks when overlaid with the example [Reaction Activity Level](https://github.com/LewisLabUCSD/CellFie/blob/master/test/suite/EscherDataTest1.csv) file:

<img src="https://github.com/LewisLabUCSD/CellFie/blob/master/Images/EscherTutorial/image5.png">


### 2.4 Saving your CellFie map
You can use the Map menu to export your CellFie visualization as a PNG or SVG file:

<img src="https://github.com/LewisLabUCSD/CellFie/blob/master/Images/EscherTutorial/image6.png">




