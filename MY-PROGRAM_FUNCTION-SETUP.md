function setup() {

My program

Within the function setup initializing a variable in addition to a CreateCanvas of 400 x 400, then we create a lines that appear with a frameRate of (10), finally we create an angleMode in DEGREES.
   
`createCanvas(400, 400);`   
    
`angleMode(DEGREES);` 
    
`frameRate(10);` 
     
`colorMode(HSB);`
    
`c = random(0,360);`

 Then I put the color Mode (HSB) with a random so that each time the program starts, it changes the lines of different colors. And in the function draw I create an if and an else to change the compositions of the lines. 

`if(angle>360){`
    `angle = 0;`
  
    

   
  
    
  
           
  
