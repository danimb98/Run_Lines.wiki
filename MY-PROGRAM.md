# function setup() {

## My program

Within the function setup initializing a variable in addition to a CreateCanvas of 400 x 400, then we create a lines that appear with a frameRate of (10), finally we create an angleMode in DEGREES.

`createCanvas(400, 400);`   
    
`angleMode(DEGREES);` 
    
`frameRate(10);` 
     
`colorMode(HSB);`
    
`c = random(0,360);`

# function draw() {

 Then I put the color Mode (HSB) with a random so that each time the program starts, it changes the lines of different colors. And in the function draw I create an if and an else to change the compositions of the lines. I also create the fill to determine what type of color we want, in this case I chose the lines to be almost transparent. The noStroke is so that the outline of the line is not black. The translate is for lines to appear both above and below the square. Then I create the rotate so that the lines appear in different positions and not be so monotonous

`if(angle>360){`
    
   `angle = 0;`

`else{`

   `angle = angle + 2;`

`fill(random(c,c+50),250,250,0.3);`

`noStroke();`

`translate(random(0,width),random(0,height));`

`rotate(random(-65,35));`

`rect(0,0,50,10);`

## PROGRAM IMAGES 
![First Capture](https://github.com/danimb98/Run_Lines/blob/master/Line_Runner_1.png)



