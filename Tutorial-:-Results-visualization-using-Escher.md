Users may easily visualize their CellFie tasks using the [Escher webtool](https://escher.github.io/#/).  For this you will need:
- File containing the list of essential reactions and their associated scores for each sample (extracted from detailScoring.csv)
- [Escher maps](https://github.com/LewisLabUCSD/CellFie/tree/master/Escher%20maps) for the CellFie tasks
- The genome-scale model used for the CellFie analysis (optional)

## 1.	Extracting reaction scores from the detailScoring matrix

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

### 1.2	Extracting sample reaction scores into a file compatible with Escher (CSV or JSON)
A data file needs to be made for every sample you want to visualize.    A CSV data file should have 1 header row, 1 reaction ID column, and 1 data value column containing the reaction scores.  To do this, simply copy-paste the essential reaction and expression score columns from detailScoring (columns 5 and 6 respectively) into a new document.  An example might look like this:

| Rxn ID      | Rxn Score  |
|-------------|------------|
|L_LACtcm     |6,181       |
|L_LACtm      |3,714       |
|NADH2_u10m   |0,001       |
|SUCD1m       |4,173       |
|PDHm         |2,637       |
|ACONTm       |4,083       |
|AKGDm        |2,637       |
|CSm          |5,044       |
|FUMm         |3,694       |
|ICDHxm       |3,924       |
|MDHm         |6,806       |
|SUCD1m       |4,173       |
|SUCOAS1m     |3,560       |

Reaction data can also be loaded in the form of a JSON file.  Check out this [Escher tutorial](https://escher.readthedocs.io/en/latest/getting_started.html#loading-reaction-gene-and-metabolite-data) to guide you in generating proper JSON data files.

## 2.	Creating CellFie Escher maps

### 2.1 Launching a blank workspace in Escher  
When you open the [Escher website](https://escher.github.io/#/), you will see a launch page that looks like this:

<img src="https://github.com/LewisLabUCSD/CellFie/blob/master/Images/EscherTutorial/image1.png">

Select None for both Map and Model (you will be uploading your own CellFie maps and models later).  Then click Load map to open the Escher builder.

### 2.2 Loading the CellFie process map
There are 6 [CellFie Escher maps](https://github.com/LewisLabUCSD/CellFie/tree/master/Escher%20maps) that can be used to visualized various metabolic processes: 
- amino acid metabolism 
- carbohydrate metabolism
- energy & nucleotide metabolism
- glycan metabolism
- lipids metabolism
- vitamin & cofactor metabolism

Use the Map menu to load a process map:

<img src="https://github.com/LewisLabUCSD/CellFie/blob/master/Images/EscherTutorial/image2.png">
 

### 2.3 Loading COBRA model (optional)
Use the Model menu to upload the COBRA model used during your CellFie run:
<img src="https://github.com/LewisLabUCSD/CellFie/blob/master/Images/EscherTutorial/image3.png">
 

### 2.4 Loading the reaction scores for the sample you want to visualize
Load your reaction scores (CSV or JSON) using the Data menu:
<img src="https://github.com/LewisLabUCSD/CellFie/blob/master/Images/EscherTutorial/image4.png">
 

Reaction scores are visualized by changing the color, thickness, and labels of reaction arrows.  The specific visual styles can be modified in the [Settings](https://escher.readthedocs.io/en/latest/getting_started.html#settings) menu.  When data is not present for a specific reaction, then the text label will read “nd” which means “no data.”

An example of carbohydrate metabolism might look like this:

<img src="https://github.com/LewisLabUCSD/CellFie/blob/master/Images/EscherTutorial/image5.png">


### 2.5 Saving your CellFie map
You can use the Map menu to export your CellFie visualization as a PNG or SVG file:

<img src="https://github.com/LewisLabUCSD/CellFie/blob/master/Images/EscherTutorial/image6.png">




