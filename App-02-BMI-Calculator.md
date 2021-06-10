# App02: Body Mass Index Calculator
## Description
Your BMI, or Body Mass Index, is a measure of your weight compared to your height. Accurate assessments of obesity are important, as being overweight or obese significantly increases your risk of a variety of medical conditions including type 2 diabetes, heart disease and cancer.

For most adults, BMI gives a good estimate of your weight-related health risks. If your BMI is over 35, your weight is definitely putting your health at risk, regardless of the factors below. However, there are some situations where BMI may underestimate or overestimate these risks in the 25-35 BMI range. The main ones are:
1. Children
2. Pregnant women.
3. Muscle Builders
4. BAME: Black, Asian and other minority ethnic groups.
## Features
1. Output a heading and a introduction explaining the application
1. Allow the use a choice of imperial (weight in stones and pounds, height in feet and inches) or metric units (weight in Kg, and height in metres)
2. Prompts the use to enter their weight and height.
3. Calculates and displays their BMI value.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
    * BMI = (weight in pounds) x 703 / (height in inches)<sup>2</sup>
4. Outputs the WHO (World Health Organisation) weight status as illustrated below
5. Displays a message explaining to BAME groups their extra risks.
6. A Mobile Phone App version of the calculator

| WHO Weight Status | BMI kg/m<sup>2</sup> |
| ----- | ------- |
| Underweight | < 18.50 |
| Normal      | 18.5 - 24.9 |
| Overweight  | 25.0 - 29.9 |
| Obese Class I | 30.0 - 34.9 |
| Obese Class II | 35.0 - 39.9 |
| Obese Class III | >= 40.0 |
## Design
### UML Activity Diagram
![Activity Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App02_ActivityDiagram.jpg)
### UML Class Diagram (10 Marks)
*The student should add a full class diagram here*
## Testing
### Console Screen Shots (12 Marks)
*The student should add one or more example screen shot(s) here which shows the application from start to finish*
1. Starting the Application
2. Inputting values
3. Outputting results
4. Displaying a message to BAME groups    

*Please replace these examples*    
![BMI Calculator](https://github.com/BNU-COMP-SHAZAIB/BNU-CO453-ConsoleApps15/blob/master/ConsoleAppProject/App02/testing%20screenshots%202/app%202%20mainpage.png)    
### Web Screen Shots (12 Marks)
*Please replace these examples*    

<img src="https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Web_BMI_Input.jpg" width="400" />    
<img src="https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Web_BMI_Menu.jpg" width=400" />    
<img src="https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Web_BMI_Output.jpg" width=400" />     
    
### BMI Chart Used
![BMI Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI_Chart.jpg)
### Black Box **OR** Unit Tests (48 Marks)
*The student should either create a table of Black Box tests which tests the lowest and highest values for each health category and for each unit system (Metric and Imperial) (24 tests) OR should create 24 Unit tests*
| Test No | Unit | Height | Weight| Expected Result low | Actual result | Comment |
|:---:|-----|------|------|------|------|------|
| 01 | Metric | 175cm | 56.35kg | 5280 | ok |  |   
| 02 | Metric | 175cm | 10560 | 10560 | ok |  |  
| 03 | Metric | 175cm | 1.0 | 1.0 | ok|  |  |  
| 04 | Metric | 175cm | 2.0 | 2.0 |ok |  |  |  
| 05 | Metric | 175cm | 1609.34 | 1609.34 | ok |  |  |  
| 06 | Metric | 175cm | 3218.69 | 3218.69 | ok |  |  |  
| 07 | Metric | 175cm | 1.0 | 1.0 | ok |  |  |  
| 08 | Metric | 175cm | 2.0 | N/A |  |  |  |  
| 09 | Metric | 175cm | 3.28084 | 3.28084 | ok |  |  |  
| 10 | Metric | 175cm | 6.56168 | 6.56168 | ok |  |  |  
| 11 | Metric | 175cm | 1.0 | 1.0 | ok |  |  |      
| 12 | Metric | 175cm | 2.0 | 2.0 | ok |  |  |  
| 13 | Imperial | 5"9 | 2.0 | 2.0 | ok |  |  |  
| 14 | Imperial | 5"9 | 2.0 | 2.0 | ok |  |  |   
| 15 | Imperial | 5"9 | 2.0 | 2.0 | ok |  |  |   
| 16 | Imperial | 5"9 | 2.0 | 2.0 | ok |  |  |   
| 17 | Imperial | 5"9 | 2.0 | 2.0 | ok |  |  |   
| 18 | Imperial | 5"9 | 2.0 | 2.0 | ok |  |  |   
| 19 | Imperial | 5"9 | 2.0 | 2.0 | ok |  |  |   
| 20 | Imperial | 5"9 | 2.0 | 2.0 | ok |  |  |   
| 21 | Imperial | 5"9 | 2.0 | 2.0 | ok |  |  |   
| 22 | Imperial | 5"9 | 2.0 | 2.0 | ok |  |  |  
| 23 | Imperial | 5"9 | 2.0 | 2.0 | ok |  |  |  
| 24 | Imperial | 5"9 | 2.0 | 2.0 | ok |  |  |        

**Black Box Tests**
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Display BAME message | weight = 200kg, height = 1m | BMI = 200 and shows BAME message and weight class | BMI = 200 BAME message and Obese Class III | ok was expected |  
| 02 | Invalid unit as number | choice = 40 | Error Message |Error: Invalid Unit Choice  | ok |  
| 03 | Invalid unit as word | choice = kg | Error Message | Error: Invalid Unit Choice | Works as expected |  
| 04 | Invalid height | height = -30 | Error message | Error: Invalid Unit Choice | ok was expected |  
| 05 | Invalid weight | weight = -48 | Error Message | Error: Invalid Unit Choice | ok was expected |  

## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. Improvement, Extension or limitation
2. Improvement, Extension or limitation
3. Improvement, Extension or limitation
4. Improvement, Extension or limitation
5. Improvement, Extension or limitation