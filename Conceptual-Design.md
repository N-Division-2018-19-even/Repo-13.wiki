## PROBLEM DEFINITION :
Design a user friendly sorting machine which is usable for people of all age groups working in a warehouse. The maximum dimensions should not exceed 40 x 40 x 40 cm so that the machine can be Portable, The machine should be able to sort structure of diameter of 2-3 cm.It should sort at least 3 colors and shapes at once and count of number of structures sorted. The machine must be able to store different sized and shaped structures at proper given positions and also the machine must do the sorting process at least for 3 hours at a stretch and the process must be semi automated, Their should be an indication after the completion of the process with a beep sound. Weight of the machine should not exceed 5 kgs and also the machine has to be build within Rs 4000/-

## Black Box:
![capture2](https://user-images.githubusercontent.com/46948921/52560601-d3463100-2e1e-11e9-945e-2f984b9fc179.PNG)

## Main Functions

1. Sorting
2. Storage of objects
3. Coding data and sensing 
4. Counting And Indication

## Input & Output
Input|output
-|-
Electrical Energy|Heat and Sound Energy
Data Code|Notification
Materials|Products


## User Interaction and System behavior
### Input Phase
User interaction|System behavior
-|-
Switch the machine on|Check if the the object to be sorted is available
-|Ask user to refill the objects Required for sorting process
Refilling the machine with the Required objects|Accepting the Objects
-|Sensing the Objects
-|Validating the objects
-|storing the objects in allocated spaces

### Sensing and Coding
User interaction|System behavior
-|-
Give the Command to Start the sorting process|Accepting the command
-|Start Sorting process
-|Sense And Accept the objects one after the other
-|Sense the shape of objects
-|sense the color of objects
-|Sort and collect the Objects To allocated spaces based on size,shape and color
-|Store Sorted objects

### Counting

User interaction|System behavior
-|-
-|Count the no of Objects sorted
-|Display the no of Objects sorted
Check for the Count|-

### Notification Or indication

User interaction|System behavior
-|-
-|Indication of process completion with beep sound
Collect the Product|-

## Functional Tree
![](https://user-images.githubusercontent.com/46950973/52695730-453f8700-2f93-11e9-93a6-af7fc5241ff5.JPG)


## Glass Box:

![untitled](https://user-images.githubusercontent.com/46948921/52691181-06570480-2f86-11e9-9c9d-5fc29c8426d2.png)

## Morphological chart:
FUNCTION|solution 1|solution 2|solution 3|solution 4
-|-|-|-|-
Storage|Bowl|Box|Colored shelf|lanes   
Indication\notification|Beep sand|led light|digital message|system power off
Count|manual counting|led display|digital message|beep sound count
Sorting|
Sensing|OEM sensor|RGB sensor|OSA sensor|OMRON 






