# EX No.3.2. CREATE 3D MODEL FROM ORTHOGRAPHIC PROJECTION
## DATE:01-12-2026
## AIM:
To create a 3D model from given orthographic projection.

## REQUIREMENTS:
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:
STEP-1: Set up the design

Open Fusion 360 and start a new design.
Set the units to mm and save the file as Ex 3.2.

STEP-2: Sketch the end lugs

Select Create Sketch and pick the XY (top) plane.
Draw a horizontal centerline and place two points 300 mm apart.
Draw an R60 arc at each outer end and join the arcs to the central strip with tangent lines.
Click Finish Sketch.

STEP-3: Extrude the base

Press E and select the profile.
Enter the lug thickness (about 20 mm) and press Enter.
![image](https://user-images.githubusercontent.com/113594316/198823371-bacc7928-28aa-45dd-a652-8833f95e3ea9.png)

STEP-4: Cut the lug holes

Create a sketch on the top face of the base.
Draw a Ø40 circle at each lug centre, using the 300 mm spacing.
Extrude with Cut using the All option.

STEP-5: Sketch the arch

Create a sketch on the Front plane.
Draw an R110 semicircle centred on the middle of the part, with its base on the lug level.
Close the profile with a straight line along the bottom.
Click Finish Sketch.
![image](https://user-images.githubusercontent.com/113594316/198823384-c72c4c0f-9650-48db-b7da-697a0f22886b.png)

STEP-6: Extrude the arch

Press E and select the semicircle.
Extrude it 150 mm, using the Symmetric option to centre it on the width.
Set the operation to Join.
![image](https://user-images.githubusercontent.com/113594316/198823390-0832a221-257e-439f-99b4-1a8beca74b56.png)

STEP-7: Cut the centre recess

Create a sketch on the Front plane.
Draw a 120 mm wide, 60 mm high rectangle centred on the arch base.
Extrude with Cut through the full 150 mm using Symmetric.
This leaves the 120 mm block opening shown in the front view.
![image](https://user-images.githubusercontent.com/113594316/198823401-1b79c82e-7665-4874-8135-52cbce3bb50d.png)

STEP-8: Drill the centre hole

Create a sketch on the top face of the arch.
Draw a Ø20 circle at the centre of the part.
Extrude with Cut using the All option.

STEP-9: Check the model

Use the Measure tool to confirm the overall length is 420 mm and the width is 150 mm.
Rotate the model and compare it with the isometric view.
![image](https://user-images.githubusercontent.com/113594316/198823408-d3d678f1-2247-41a2-abdd-b9a8918daef8.png)
STEP-10: Create the drawing sheet

Go to File > New Drawing > From Design and choose ISO, A3, 1:1 (or a smaller scale such as 1:2 if the part does not fit).
Insert the Front, Top, Right and Isometric views.
Add dimensions and centrelines, and fill in the title block (Ex 3.2).
Export as PDF.
![image](https://user-images.githubusercontent.com/113594316/198823415-9d0a9454-b197-44bf-b90f-179c75602500.png)

## INPUT:
![image](https://user-images.githubusercontent.com/113594316/198823540-38a1b79a-1f68-4876-add9-adf59b98b386.png)

## OUTPUT:
<img width="1213" height="864" alt="edm ex 3 2" src="https://github.com/user-attachments/assets/367922ed-742d-42a3-9234-6c38ddcf2568" />

## RESULT:
Thus, 3D model is created from orthographic projection.



