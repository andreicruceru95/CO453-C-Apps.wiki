# App01: Distance Converter
## Description
This App allows the user to convert distances measured in one unit of distance into another unit of distance, for example it will convert a distance measured in miles into the same distance measured in feet. 
The App allows the user to convert between any of the following distance units:
<ul>
<li>Feet</li>
<li>Meters</li>
<li>Kilometres</li>
<li>Miles</li>
<li>Centimetres</li>
<li>Milometers</li>
<li>Nanometres</li>
<li>Yards</li>
<li>Nautical Miles</li>
<li>Micrometres</li>
</ul>
## Design: UML Activity Diagram
![App01 Activity Diagram](https://github.com/andreicruceru95/CO453-C-Apps/blob/master/ConsoleAppProject/App01/Documentation/App01-Activity.JPG)

## Design: UML Class Diagram (10 Marks)
*The student should add a Class diagram of the completed App01 here*
![App01 Class Diagram](https://github.com/andreicruceru95/CO453-C-Apps/blob/master/ConsoleAppProject/App01/Documentation/App01.jpg)

## Testing: Screen Shots (16 Marks)
### The first step is picking one of the distance units from a list.
![Screen Shot](https://github.com/andreicruceru95/CO453-C-Apps/blob/master/ConsoleAppProject/App01/Documentation/DistanceConvertor-first%20step.JPG)

### The input number is validated to not allow a number outside 1 and the length of the list.
![Screen Shot](https://github.com/andreicruceru95/CO453-C-Apps/blob/master/ConsoleAppProject/App01/Documentation/DistanceConvertor-choice-validation.JPG)

### The result is then printed on the screen.
![Screen Shot](https://github.com/andreicruceru95/CO453-C-Apps/blob/master/ConsoleAppProject/App01/Documentation/DistanceConvertor-result.JPG)

## Unit Testing (24 Marks)
![Unit Testing](https://github.com/andreicruceru95/CO453-C-Apps/blob/master/ConsoleAppProject/App01/Documentation/test.JPG)

## Web App Screen Shots
### The application also has a Web interface version
![Screen Shot](https://github.com/andreicruceru95/CO453-C-Apps/blob/master/ConsoleAppProject/App01/Documentation/DistanceConverter-web-start.JPG)
![Screen Shot](https://github.com/andreicruceru95/CO453-C-Apps/blob/master/ConsoleAppProject/App01/Documentation/DistanceConverter-web-result.JPG)

*This screen shot needs replacing by the students own unit testing*
## Testing: Black Box (30 Marks)
## Valid Data
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Miles to Feet | miles = 1.0 | 5280 | 5280 | ok |
| 02 | Miles to Feet | miles = 2.0 | 10560 | 10560 | |
| 03 | Feet to Miles | feet = 5280 | 1 | 1 | |
| 04 | Feet to Miles | feet = 10560 | 2 | 2 | |
| 05 | Miles to Metres | miles = 1.0 | 1609.34 | 1609.34 | |
| 06 | Miles to Metres | miles = 1.0 | 3218.69 | 3218.69 | |
| 07 | Metres to Miles | metres = 1609.34 | 1.0 | 1.0 | |
| 08 | Miles to Metres | metres = 3218.69 | 2.0 | 2.0 | |
| 09 | Metres to Feet | metres = 1.0 | 3.28084 | 3.28084 | |
| 10 | Metres to Feet | metres = 2.0 | 6.56168 | 6.56168 | |
| 11 | Feet to Metres | feet = 3.28084 | 1.0 | 1.0 | |
| 12 | Feet to Metres | feet = 6.56168 | 2.0 | 2.0 | |

## Invalid Data
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Invalid distance | miles = 1.0m | Error Message | Error Message: Please enter numbers only | |
| 02 | Invalid unit | choice = 55 | Error Message | Error Message: Please select numbers between 1 and <List Size> | |
| 03 | Invalid number | choice = "miles" | Error Message | Error Message: Please enter numbers only | |
## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. Web Interface improvement. The page needs more components to improve the layout.
2. Web Interface improvement. Display the result on a separate page.
3. Web Interface improvement. Save the conversion history in a database or collection.
4. Web Interface Improvement. Display data analysis about the conversion.
5. Console Version improvement. Return to Main Menu of the program after a conversion.
6. Console Version improvement. Ask the user if they would like to proceed with another conversion.
