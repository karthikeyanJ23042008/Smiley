# Ex07 Smiley Drawing using HTML5 Canvas
## Date:7/12/2026
## AIM:
To design a web application to draw a smiley face using HTML5 Canvas and JavaScript.
## DESIGN STEPS:
### Step 1:
Create an HTML5 web page with a Canvas element for drawing the smiley face.

### Step 2:
Set the width and height of the Canvas and define its drawing area.

### Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

### Step 4:
Use different colors and drawing methods to create the face, eyes, nose and smiling mouth.

### Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

### Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

## PROGRAM
```

<html>
<head>
<title>Smiley Face</title>
</head>

<body bgcolor="yellow">
<center>

<canvas id="myCanvas" width="800" height="750"></canvas>

<script>

var c = document.getElementById("myCanvas");
var ctx = c.getContext("2d");


ctx.beginPath();
ctx.arc(400,300,200,0,2*Math.PI);
ctx.fillStyle = "green";
ctx.fill();

ctx.beginPath();
ctx.arc(330,250,30,0,2*Math.PI);
ctx.fillStyle = "white";
ctx.fill();

ctx.beginPath();
ctx.arc(470,250,30,0,2*Math.PI);
ctx.fill();

ctx.beginPath();
ctx.arc(330,260,15,0,2*Math.PI);
ctx.fillStyle = "black";
ctx.fill();

ctx.beginPath();
ctx.arc(470,260,15,0,2*Math.PI);
ctx.fill();

ctx.beginPath();
ctx.arc(400,350,80,0,Math.PI);
ctx.fillStyle = "red";
ctx.fill();
ctx.font="30px Arial";
ctx.fillstyle="blue";
ctx.fillText("Karthikeyan J",295,90);

</script>

</center>
</body>
</html>


```
## OUTPUT
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/0dd37def-7a93-466a-b41c-e9aefdeb6df8" />



## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
