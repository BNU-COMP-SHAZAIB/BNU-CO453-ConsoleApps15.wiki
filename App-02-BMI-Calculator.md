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
![Class Diagram](https://github.com/BNU-COMP-SHAZAIB/BNU-CO453-ConsoleApps15/blob/master/ConsoleAppProject/App02/testing%20screenshots%202/class%20diagram%20app02.png)
## Testing
### Console Screen Shots (12 Marks)
*The student should add one or more example screen shot(s) here which shows the application from start to finish*
1. Starting the Application
2. Inputting values
3. Outputting results
4. Displaying a message to BAME groups
![Screen Shot](https://github.com/BNU-COMP-SHAZAIB/BNU-CO453-ConsoleApps15/blob/master/ConsoleAppProject/App02/testing%20screenshots%202/app%202%20mainpage.png)
![Screen Shot](https://github.com/BNU-COMP-SHAZAIB/BNU-CO453-ConsoleApps15/blob/master/ConsoleAppProject/App02/testing%20screenshots%202/bmi%20imperial.png)
![Screen Shot](https://github.com/BNU-COMP-SHAZAIB/BNU-CO453-ConsoleApps15/blob/master/ConsoleAppProject/App02/testing%20screenshots%202/bmi%20main.png)    
  
### Web Screen Shots (12 Marks)        
    
### BMI Chart Used
![BMI Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI_Chart.jpg)

### Black Box **OR** Unit Tests (48 Marks)
*The student should either create a table of Black Box tests which tests the lowest and highest values for each health category and for each unit system (Metric and Imperial) (24 tests) OR should create 24 Unit tests*
| Test No | Unit | Height | Weight| Expected Result | Actual result | Comment |
|:---:|-----|------|------|------|------|------|
| 01 | Metric Upper | 175cm | 56.35kg | 18.4 Underweight | 18.4 Underweight | As expected  |   
| 02 | Metric Lower | 175cm | 31kg | 10 Underweight | 10 Underweight | As expected |  
| 03 | Metric Upper | 175cm | 76.26 | 24.9 Normal | 24.9 Normal | As expected |  
| 04 | Metric Lower | 175cm | 57kg | 18.5 Normal |18.5 Normal | As expected |  
| 05 | Metric Upper | 175cm | 91.57kg | 29.9 Overweight | 29.9 Overweight | As expected |  
| 06 | Metric Lower | 175cm | 76.56kg | 25 Overweight | 25 Overweight | As expected |  
| 07 | Metric Upper | 175cm | 106.88kg| 34.9 Obese Class I | 34.9 Obese Class I | As expected |  
| 08 | Metric Lower | 175cm | 91.88kg | 30 Obese Class I | 30 Obese Class I | As expected |  
| 09 | Metric Upper | 175cm | 122.19kg | 39.9 Obese Class II | 39.9 Obese Class II | As expected |  
| 10 | Metric Lower | 175cm | 107.19kg | 35 Obese Class II | 35 Obese Class II | As expected |  
| 11 | Metric Upper | 175cm | 200kg | 65.3 Obese Class III | 65.3 Obese Class III | As expected |      
| 12 | Metric Lower | 175cm | 122.5kg | 40 Obese Class III | 40 Obese Class III | As expected |  
| 13 | Imperial Upper | 5"9 | 124.61lb | 18.4 Underweight | 18.4 Underweight | As expected  |  
| 14 | Imperial Lower | 5"9 | 67.72lb | 10 Underweight | 10 Underweight | As expected  |   
| 15 | Imperial Upper | 5"9 | 168.63lb | 24.9 Normal | 24.9 Normal | As expected |    
| 16 | Imperial Lower | 5"9 | 125.29lb | 18.5 Normal |18.5 Normal | As expected |   
| 17 | Imperial Upper | 5"9 |  202.49lb | 29.9 Overweight | 29.9 Overweight | As expected |   
| 18 | Imperial Lower | 5"9 | 169.31lb | 25 Overweight | 25 Overweight | As expected |  
| 19 | Imperial Upper | 5"9 | 236.36lb | 34.9 Obese Class I | 34.9 Obese Class I | As expected |   
| 20 | Imperial Lower | 5"9 | 203.17lb | 30 Obese Class I | 30 Obese Class I | As expected |  
| 21 | Imperial Upper | 5"9 | 270.22lb | 39.9 Obese Class II | 39.9 Obese Class II | As expected |   
| 22 | Imperial Lower | 5"9 | 237.03lb | 35 Obese Class II | 35 Obese Class II | As expected |  
| 23 | Imperial Upper | 5"9 | 406.34lb | 60 Obese Class III | 40 Obese Class III | As expected |  
| 24 | Imperial Lower | 5"9 | 270.9lb | 40 Obese Class III | 40 Obese Class III | As expected |        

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
1. Sex - A limitation with my application is that it does not take into account the gender of the user so the results may not be as accurate as they should be, this is because ones biological sex can have a big impact due to BMI being calculated separately for both genders. If in future my app ould incorporate this it would be increase its accuracy dramatical and benefit more users.
2. Health Advice  - After the user receives their BMI value, it would be very helpful to them if the application had advice on how reach a healthy BMI ( such as dietary advice and calorie intake for the user) if the user doesn't have one also relevant links that would direct the user to NHS pages on how to seek professional help and advice. If the user has a healthy BMI the application should reward them with a happy message such as good job keep it up, thus it can psychology reward users for being healthy.
3. Drop Menu - a drop down menu that could allow the user to switch between Metric and Imperial at any moment throughout the applications use would make it very convenient and easy for the user to switch between the two units. This would increase the usability and make the app easier to use for multiple users without needing to reset the application.
4. BMI Chart - A BMI chart on the app would help the user easily identify what healthy weight ranges are for their height, and if the user is young and still increasing in height they, or a parent could use it to keep track of their child's BMI throughout his or her growth (puberty). This could increase the use case of the app and allow tracking of the BMI through growth.
5. Weight lose - After the user is given their BMI and there weight class, they should be told how much weight in the unit chosen they should lose in order for them to reach a healthy BMI in comparison to their weight and height. This would improve the use case of the app as this gives users a target and they can comeback and see how close they are to reaching it.