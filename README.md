# Ex.No.-1.2-Design and Draft the given 2D Sketches in modelling software.

## AIM
 To sketch the given drawing with dimensions using fusion 360 tool.
 
## REQUIREMENTS
 1. Autodesk fusion 360
 2. Windows 10
 3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
 4. 2.5 Mbps or faster download; 500 Kbps or faster upload 
 
 ## PROCEDURE
1. Open Autodesk Fusion 360 and create a new design. From the Design workspace, choose Create Sketch, then select the XY plane (Top plane). Set the view to Top so the sketch is easy to construct and dimension. 

2. The sketch origin should be the centre of the large central opening. Draw horizontal and vertical construction lines through the origin, or use the existing sketch axes. Keep the vertical axis as the mirror line for the symmetric outer profile. 

3. Use Create > Circle > Center Diameter Circle and place the first circle at the origin. Enter the central hole diameter shown in the drawing. Add concentric circles for the central ring and its outer boundary using the labelled radii (including the R32 and R40 callouts where they correspond to the drawing). Apply concentric constraints so the circles remain centred together. 
<img width="1600" height="744" alt="image" src="https://github.com/user-attachments/assets/e7cbb8f5-8ed7-4edf-9dfd-fa71b96a340b" />

4. Create one circle for each of the six outer holes. Use the horizontal and vertical construction axes to align the left and right holes, and place the upper and lower pairs symmetrically. Apply the shown spacing dimensions (such as the 50 mm horizontal offsets and 60 mm vertical offsets) and the appropriate radius callouts. Use Sketch Dimension to enter exact values rather than estimating by eye.
<img width="1330" height="904" alt="image" src="https://github.com/user-attachments/assets/3f7ffac3-6ce3-4389-b66f-d44fea6558d9" />


5. Use the Arc tools (for example, 3-Point Arc or Tangent Arc) and lines to connect the lobes around the six holes. Follow the reference’s rounded shoulders and inward curves between the top, side, and bottom lobes.<img width="1600" height="791" alt="image" src="https://github.com/user-attachments/assets/4a1e0479-6709-4bf2-8dcb-20b8aefb42ce" />
 Apply tangent constraints where arcs meet, and use equal-radius constraints for matching rounded ends where appropriate. Avoid leaving small gaps or overlapping segments.
<img width="1536" height="1001" alt="image" src="https://github.com/user-attachments/assets/0311ebe5-f079-4fd6-b577-b78e24bb07b7" />


6. Build the center opennings within the central ring, draw the radial slot or spoke openings shown in the reference. Use lines and arcs to form one opening, then use Sketch > Circular Pattern around the origin to repeat it evenly. If preferred, create the openings manually with construction rays and equal angular spacing. Preserve the narrow central cross/web and the small gap dimension marked in the drawing.


7. If you created only half of the outer boundary, select its sketch entities and choose Sketch > Mirror, then select the vertical construction axis as the mirror line. Add coincident, tangent, horizontal/vertical, concentric, and equal constraints where appropriate. Blue geometry is under-constrained; continue adding dimensions and constraints until the intended shape is stable.


8. Use Sketch Dimension (D) to add all readable radius and linear dimensions from the reference, including the R15, R20, R21, 50 mm, 60 mm, and 20 mm callouts where applicable. Check that the six holes and outer lobes are symmetric, the central circles are concentric, and the profile is closed if it will later be extruded. Resolve any red constraint warnings or duplicate dimensions.


9. Click Finish Sketch. Rotate the view only if needed to inspect the profile. Save the design with a descriptive name. If a 3D plate is required, select the closed outer profile and use Extrude; otherwise, leave the file as a 2D sketch.<img width="1365" height="1600" alt="image" src="https://github.com/user-attachments/assets/aba4b001-a944-4dd4-97aa-e3c70603ade6" />

10. After finishing the sketch, switch to drawing mode and draw the dimensions of the completed shape.

 ## OUTPUT
<img width="1917" height="950" alt="Screenshot 2026-11-30 182401" src="https://github.com/user-attachments/assets/aac62a45-5bf9-41fb-ae20-a1efdfda8cf1" />

 
 <img width="1917" height="948" alt="Screenshot 2026-11-30 183259" src="https://github.com/user-attachments/assets/ea344cb7-a7c1-4f7c-840b-c78d2dab3b3b" />

 
 ## RESULT
 Thus the given sketch is drawn and drafted using fusion 360 tool.
