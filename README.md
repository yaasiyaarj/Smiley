# Ex07 Smiley Drawing using HTML5 Canvas
## Date:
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

<html>
    <head>
        <title>SMILE FACE</title>
    </head>
<body bgcolor="GREY" >
    <center>
    <h1> YAASIKA  <h1>
        <h2>26018092</h2>
    <canvas id="a" width="600" height="600" style="border:4px bisque"></canvas>
    <script>
        var c=document.getElementById("a");
        var ctx=c.getContext('2d');
        ctx.fillStyle="lightpink"
        ctx.fillRect(0,0,600,600);
        ctx.lineWidth=5;
        ctx.lineStyle=" #90c2f8";
        ctx.beginPath();
        ctx.arc(250, 250, 150, 0, 2 * Math.PI);
        ctx.fillStyle = "Lightyellow";
        ctx.fill();
        ctx.strokeStyle = "red";
        ctx.lineWidth = 9;
        ctx.stroke();
        ctx.beginPath();
        ctx.arc(195, 190, 10, 0, 4 * Math.PI);
        ctx.fillStyle = "skyblue";
        ctx.fill();
        ctx.stroke();
        ctx.beginPath();
        ctx.arc(305, 190, 10, 0, 4 * Math.PI);
        ctx.fillStyle = "black";
        ctx.fill();
        ctx.stroke();
        ctx.beginPath();
        ctx.arc(305, 195, 12, 0, 2 * Math.PI);
        ctx.fillStyle = "black";
        ctx.fill();
        ctx.beginPath();
        ctx.arc(195, 195, 12, 0, 2 * Math.PI);
        ctx.fillStyle = "black";
        ctx.fill();
        ctx.beginPath();
        ctx.arc(250, 260, 75, 0.2, Math.PI - 0.2);
        ctx.lineWidth = 5;
        ctx.strokeStyle = "red";
        ctx.stroke();
    </script>
</center>
</body>
</html>

## OUTPUT

![alt text](image.png)

## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
