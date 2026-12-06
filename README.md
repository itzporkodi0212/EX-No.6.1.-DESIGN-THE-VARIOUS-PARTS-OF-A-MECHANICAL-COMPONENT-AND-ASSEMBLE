# EX-No.6.1. DESIGN THE VARIOUS PARTS OF A MECHANICAL COMPONENT AND ASSEMBLE

## DATE:04/12/2026

## AIM: 
To Design the various parts of a mechanical component and assemble it using a bottom-up approach then convert it into the orthographic view

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 4 GB of RAM (integrated graphics recommend 6 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## COMMANDS USED:
### Align: 
The Align tool allows you to align, distribute or organize selected elements, annotations, tags and text along the axis you specify. Furthermore, the Arrange feature will automatically neatly place your tags around the current view.
The Align plug-in for Autodesk® Revit® can help to save time while producing complex drawings with large sets of annotation.
Just select a few elements and the Align tool will sort them for you.

### Derive:
Insert design elements such as Components, Bodies, Sketches, Work geometry, Flat patterns or parameters from another design.
The inserted elements update with changes to the original design

### Move: Moves the selected face, body, sketch, or construction geometry a specified distance or angle.
Select the objects to modify then specify the distance or angle. Use set pivot to reposition the manipulator

## PROCEDURE:
Part 1: LINK (thickness 4)

Dimensions: hole centres 45 apart, Ø6 holes, end radius R5, bar width 5, overall length 55. The bar width follows from the 36.34 straight length between the end circles.

Create a sketch on the XY plane.
<img width="650" height="852" alt="create sketch" src="https://github.com/user-attachments/assets/cd1054b3-835e-4908-8450-e7689d58481f" />

Draw two R5 circles with centres 45 apart on the vertical axis, with a Ø6 circle concentric in each.
Draw the bar as two parallel lines 5 apart, centred between the circles and tangent to both.
Trim the inner arcs so you get one closed outline.
<img width="652" height="282" alt="trim" src="https://github.com/user-attachments/assets/cb025ae3-261b-4e72-b609-7d5d85f1ed7c" />

Press E, select the outline with the Ø6 circles left unselected, and extrude 4 mm.

Part 2: PLATE (thickness 4, 65.29 × 63.41)

Assumptions:

The slanted edges are at 45°, which matches the drawing's lengths closely.
The hole positions aren't dimensioned in your image, so I've read them off the drawing.
Create a sketch on the XY plane.
Draw the outline with the Line tool, going round the shape:
Bottom edge: 25.
Lower-left slope: 20.62 at 45°.
Left edge: 30, vertical.
Upper-left slope: 26.47.
Top edge: 20, horizontal.
Upper-right slope: 26.47, ending at a short horizontal run to the right edge.
Right edge: 20, vertical.
Step: 14.2, horizontal, going left.
Lower-right slope: 27.8, back to the start of the bottom edge.
Dimension the overall size as 65.29 wide × 63.41 high. These two dimensions should drive the shape, so delete any redundant ones.
Add the holes:
Three Ø6 holes: two near the top edge, aligned with the ends of the 20 edge, and one near the left edge.
Two Ø4 holes near the bottom edge, aligned with the ends of the 25 edge.
One slot (Slot → Centre to Centre), with its centres 15 apart and a 6 mm width (R3).
<img width="917" height="477" alt="slot c to centre" src="https://github.com/user-attachments/assets/baec548a-b885-4e11-a714-5b0360b258d8" />

Press E, select the outline and leave the holes and slot unselected, then extrude 4 mm.
Use Fillet (F) with R3 on the corner at the right edge only, if your sheet shows it there.
<img width="772" height="385" alt="fillet" src="https://github.com/user-attachments/assets/b2469200-3798-4bc0-b345-57e566559734" />

Part 3: GEAR LINKAGE (thickness 4)

Assumptions:

Top circle centre to bottom hole centre is about 50. This is inferred from the overall 71.97 = 5 + 50 + about 16.97.
The tooth count isn't given. Count the teeth on your drawing.
Create a sketch on the XY plane.
Draw an R15 circle at the origin, with a Ø6 hole (R3) at its centre.
Draw the arm: a 10 wide rectangle running down from the circle, ending in an R5 round end about 50 below the origin, with a Ø6 hole (R3) at its centre.
Trim the lines inside the disc.

Press E and extrude 4 mm, leaving the holes unselected.
Gear tooth
Create a sketch on the top face.
Draw one tooth from Detail A: base about 2.06, tip 1, height about 1.54. Make the tooth sit on the R15 circle.
Extrude it 4 mm with Join.
<img width="697" height="587" alt="Screenshot 2026-12-01 091122" src="https://github.com/user-attachments/assets/292f240b-f630-4b1f-a8b1-56957752889c" />
Circular Pattern (Create → Pattern → Circular Pattern):
Select the tooth feature and set the Axis to the disc's centre.
Set the angle to the gear's span (about 200°, from the drawing) and the quantity to the number of teeth you counted.



Assumptions: the 154.44° dimension is measured from the horizontal at the bottom, so the arm leans about 25.56° from vertical. Check this against your sheet.

Create a sketch on the XY plane.
<img width="650" height="852" alt="create sketch" src="https://github.com/user-attachments/assets/98d6a753-17ba-40f8-89b5-1a38e6eee175" />

Bottom obround:
Draw two circles 25 apart vertically, each with an R6 outline and an R3 hole (Ø6).
Join the outlines with two tangent lines.
Arm:
From the top of the obround, draw the left edge 113 long, leaning at the angle above.
Draw the right edge 74 long, with the step of 30 and 12 at the bottom.
Add the R3 corner fillets, then close the top with the 44.96° end: tip width 7, chamfer length 9.9, with an R3 corner.
Use Sketch Dimension (D) to enforce the overall size: 149.84 high × 58.99 wide.
<img width="727" height="762" alt="sketch dimension" src="https://github.com/user-attachments/assets/4edaffae-188b-4eb6-bef8-e901156f4081" />

Press E and extrude 10 mm, leaving the Ø6 holes unselected.
Set the view cube to Home.

## INPUT: 

#### LINKAGE
![image](https://user-images.githubusercontent.com/113594316/199413513-8fa5b9db-0546-49d0-ad4c-230b22984d3c.png)

#### BASE PLATE  
![image](https://user-images.githubusercontent.com/113594316/199413545-3b2fd515-6e27-4d28-9da3-c9ce20cb2a42.png)

#### GEAR LINKAGE
![image](https://user-images.githubusercontent.com/113594316/199413566-05708531-fc78-44c9-ab98-4f8a9066d318.png)

#### FINGER
![image](https://user-images.githubusercontent.com/113594316/199413594-5de9578e-5800-4e69-8c76-6a5749e31805.png)

#### ASSEMBLED VIEW
![image](https://user-images.githubusercontent.com/113594316/199413636-df0a61ce-964f-490d-9a16-e5986ebbf403.png)

## OUTPUT:


<img width="990" height="688" alt="Screenshot 2026-12-06 152543" src="https://github.com/user-attachments/assets/929781be-4092-45f5-8b02-a045118242cc" />
<img width="887" height="563" alt="Screenshot 2026-12-06 152116" src="https://github.com/user-attachments/assets/dadf18a0-37ad-4234-82b5-8b048bfec276" />

## RESULT:
Thus, a design of various parts of a mechanical component and assemble it using a bottom-up approach in orthographic view has been done
