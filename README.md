# EX.No.-2.2 CREATE A 3D SOLID MODEL FROM ISOMETRIC DRAWING
## Date :14.10.26

## AIM: 

To create a 3Dmodel from the given isometric drawing using fusion 360 tool. 

## REQUIREMENTS:
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE
STEP 1: Create and prepare the design
1. Open Autodesk Fusion.
2. Select File > New Design if you do not already have a blank design open.
3. In the Browser on the left, expand Document Settings.
4. Check the units. If needed, click the units setting and select Change Active Units > mm.
5. Save the design using File > Save. Give it a clear name, such as Mounting Bracket.
6. Keep the Browser and Timeline visible. The Browser lists bodies and sketches; the Timeline at the bottom records the features you create.
7.<img width="292" height="227" alt="Screenshot 2026-11-17 203411" src="https://github.com/user-attachments/assets/59932ae3-3474-48e0-9bf7-14b25519ee2a" />
  
STEP 2: Plan the orientation
1. Use the ViewCube in the upper-right corner to identify the top, front, and side directions.
2. In this procedure, the base is drawn on the XY plane and extruded upward.
3. The two mounting holes go through the base.
4. The upright support rises from the middle of the base.
5. The rib braces the upright.
6. The rear arm extends from the top of the upright and ends in a raised ring.
This order makes it easier to sketch each feature on a flat face or plane.


STEP 3: Sketch the base outline
1. Select Create Sketch.
2. Select the XY plane.
3. Select Create > Rectangle > Center Rectangle.
4. Click the origin to place the rectangle’s center.
5. Move the pointer to draw a long rectangle, then click to finish.
6. Press D to start Sketch Dimension.
7. Click one long edge, move the pointer away, and click to place the dimension. Enter the base’s overall length.
8. Click a short edge and enter the base’s width.
9. If your assignment gives a specific base shape with rounded ends, you can draw the rounded outline directly using lines and arcs. For this image, a simple approach is to create a central rectangle and add circular ends in a later sketch.
10. Select Finish Sketch.
11.<img width="437" height="522" alt="Screenshot 2026-11-17 215440" src="https://github.com/user-attachments/assets/2dbc91a8-7cf9-42d7-9de2-05cc7c6e7251" />

STEP 4: Extrude the base plate
1. Select Solid > Create > Extrude, or press E.
2. Click the base profile.
3. Enter the base plate thickness in Distance.
4. Set Operation to New Body, since this is the first solid.
5. Check the preview to make sure the plate extends upward from the XY plane.
6. Select OK.

   
STEP 5: Add rounded ends to the base, if needed
If you drew a rectangular base in Step 3, add the round ends now:
1. Select Create Sketch and click the top face of the base.
2. Choose Create > Circle > Center Diameter Circle.
3. Draw one circle centered on the left end of the rectangle and one on the right end.
4. Set each circle’s diameter so it matches the base width.
5. Select Finish Sketch.
6. Press E and select the two circle regions that extend beyond the rectangle.
7. Extrude them by the base plate thickness and set Operation to Join.
8. Select OK.
The circles should meet the rectangular plate so the base has rounded ends. If your Fusion version allows you to select the full combined profile at the start, you can instead sketch the rounded outline as one closed shape and extrude it once.


STEP 6: Sketch and cut the two mounting holes
1. Select Create Sketch and click the top face of the base plate.
2. Select Create > Circle > Center Diameter Circle.
3. Draw the first hole near the center of the left rounded end.
4. Draw the second hole near the center of the right rounded end.
5. Press D and set the hole diameters from the assignment.
6. Position the holes with dimensions from the base edges or from the base centerline, if those measurements are available.
7. Select Finish Sketch.
8. Press E and select both circular profiles.
9. In the Extrude dialog, set Operation to Cut.
10. Set Extent to Through All, so both holes pass through the full plate.
11. Select OK.

    
STEP 7: Sketch the upright support
1. Select Create Sketch.
2. Choose a vertical plane that passes through the center of the base, such as the XZ plane.
3. Select Create > Rectangle > Two-Point Rectangle.
4. Draw the side profile of the upright: a rectangle that starts at the base and rises to the support’s required height.
5. The rectangle should be placed in the middle region of the base, leaving space for the rounded ends and holes.
6. Press D to dimension the support’s height and its thickness in this side view, if those values are known.
7. Make sure the bottom edge of the rectangle meets the top of the base.
8. Select Finish Sketch.
9.<img width="431" height="542" alt="Screenshot 2026-11-17 221316" src="https://github.com/user-attachments/assets/54c7cea1-52d6-4bbb-a55d-5791c245dde8" />
   
STEP 8: Extrude the upright support across the base
1. Press E or select Solid > Create > Extrude.
2. Select the upright rectangle profile.
3. Enter the support’s width across the base.
4. If the support should be centered, choose Symmetric or Two Sides in the direction options, if available.
5. Set Operation to Join so the upright becomes part of the base.
6. Check the preview from the isometric view.
7. Select OK.

   
STEP 9: Sketch the sloping rib
1. Select Create Sketch and choose a vertical plane that shows the side profile of the rib clearly.
2. Select Create > Line.
3. Draw a closed triangular profile on the side of the upright:
   - Start at the base near the front of the upright.
   - Draw a diagonal line upward to the upper part of the upright.
   - Draw a vertical line down along the upright.
   - Draw the bottom line back to the starting point along the base.
4. Press D to add dimensions for the rib’s length and height if your assignment provides them.
5. Check that the triangle forms a closed shaded region. If it does not shade, one or more lines may not meet.
6. Select Finish Sketch.
7.<img width="481" height="575" alt="Screenshot 2026-11-16 031522" src="https://github.com/user-attachments/assets/94342721-14d9-4372-b8f1-a7e69968909c" />
   
STEP 10: Extrude the sloping rib
1. Press E.
2. Select the triangular profile.
3. Enter the rib’s width. It can be narrower than the upright, as shown in the picture.
4. Set Operation to Join.
5. Check the direction arrow. The rib should extend across the bracket and connect to the base and upright.
6. Select OK.
   
STEP 11: Create the rear arm sketch
1. Select Create Sketch and click the top face of the upright, or choose a horizontal plane at the height where the arm begins.
2. Select Create > Rectangle > Two-Point Rectangle.
3. Draw a long rectangle from the upright toward the rear of the bracket.
4. Set the arm’s length and width using D and the assignment dimensions.
5. Make sure one end of the arm overlaps or touches the upright so it can join to it.
6. Select Finish Sketch.

STEP 12: Extrude the rear arm
1. Press E.
2. Select the rectangular arm profile.
3. Enter the arm’s thickness.
4. Set Operation to Join.
5. Check the preview to ensure the arm extends away from the upright in the correct direction.
6. Select OK.
   
STEP 13: Sketch the rear ring
1. Select Create Sketch and click the top face at the rear end of the arm.
2. Select Create > Circle > Center Diameter Circle.
3. Draw the outside circle of the ring.
4. Draw a second, smaller circle with the same center for the hole.
5. Press D to set both diameters.
6. Position the circles at the center of the arm’s end.
7. Select Finish Sketch.
   
STEP 14: Extrude the ring
1. Press E.
2. Select the ring-shaped area between the two circles, not the inner circular profile.
3. Enter the ring height.
4. Set Operation to Join.
5. Check the preview to confirm the center remains open.
6. Select OK.
7. <img width="381" height="107" alt="Screenshot 2026-11-16 031737" src="https://github.com/user-attachments/assets/8112423c-5512-45ad-b91f-7709794383fa" />
   
STEP 15: Inspect and adjust the bracket
1. Use the ViewCube to inspect the model from the top, front, side, and isometric views.
2. Check that the base has two through-holes.
3. Check that the upright rises from the center area of the base.
4. Check that the rib connects the base to the upright and has a sloping face.
5. Check that the rear arm extends from the upright.
6. Check that the ring is at the end of the arm and that its hole is open.
7. If a feature is misplaced, right-click its sketch or feature in the Timeline and choose Edit Sketch or Edit Feature.
   
STEP 16: Save the finished design
1. Press Ctrl+S or select File > Save.
2. Confirm the design name and save location.
3. Rotate to an isometric view before taking a screenshot for your assignment.







## INPUT:
<img width="827" height="715" alt="Screenshot 2026-11-16 030508" src="https://github.com/user-attachments/assets/53891b69-50e8-4d47-8504-9f35bf43620a" />

## OUTPUT:
<img width="995" height="712" alt="WhatsApp Image 2026-11-16 at 3 09 59 AM" src="https://github.com/user-attachments/assets/d6bd4cda-a383-4b4f-b97d-6db196d8854d" />



## RESULT: 
Thus, the 3D model is created from given isometric drawing.


