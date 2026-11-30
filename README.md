# EX.No.-2.2 CREATE A 3D SOLID MODEL FROM ISOMETRIC DRAWING
## Date :

## AIM: 

To create a 3Dmodel from the given isometric drawing using fusion 360 tool. 

## REQUIREMENTS:
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

##PROCEDURE:
1.	Open Fusion 360, create a New Design, and set the document units to mm.
2.	Select Create > Create Sketch and choose the XY (base) plane.
 
<img width="307" height="259" alt="image" src="https://github.com/user-attachments/assets/03ade312-a7d2-4e09-96c1-233700c6bb90" />

3.	Base plate: draw two circles of radius 18 mm with their centres 56 mm apart, join them with tangent lines, and draw a diameter 18 mm hole concentric with each circle.
4.	Use Modify > Trim  to remove the unwanted sketch lines. Trim removes overlapping or unwanted line segments up to the nearest intersection.
 <img width="307" height="127" alt="image" src="https://github.com/user-attachments/assets/4804861a-1e8f-465d-b8be-d4c60a9e8d76" />

Trim command
5.	Mirror (optional, for symmetric features): go to Create > Mirror, click Objects and select the sketch curves to copy, click Mirror Line and select a sketch line or construction line, then click OK. Symmetry constraints keep both sides equal.
6.	Click Finish Sketch on the right side of the toolbar.
 <img width="438" height="341" alt="image" src="https://github.com/user-attachments/assets/ee1ccb1d-eccf-4f9e-9a10-ffb622629d9c" />

7.	Select the sketch profile and use Extrude to give the base plate a thickness of 8 mm.
 <img width="597" height="370" alt="image" src="https://github.com/user-attachments/assets/c82034d1-69ac-40db-b89f-b95de8c5db93" />

Extrude command
8.	 Start a new sketch on the top face of the base plate, draw a 40 × 10 mm rectangle along the back edge and extrude it by 32 mm.

 <img width="563" height="413" alt="image" src="https://github.com/user-attachments/assets/356b4fa5-354f-457f-a179-1182f0ff6f2f" />

9.	Top arm: start a sketch on the top face of the post. Draw a Ø30 mm circle with its centre 52 mm from the post, join it to the 40 mm post width with tangent lines, and add a Ø20 mm hole. Extrude the arm by 10 mm.
10.	Rib: sketch the triangular rib on the side face of the post, 12 mm thick, and extrude it (or use Create > Rib) so that it joins the post and the base plate.
11.	Save the design using Ctrl+S.
12.	Select Design > Drawing > From Design.
13.	Choose the drawing type and orientation as Manual and Landscape respectively.
<img width="816" height="416" alt="image" src="https://github.com/user-attachments/assets/713237c2-22ac-4640-8796-b911a515d1b9" />

 
14.	Place the base view of the bracket on the sheet, add the top and side projected viewsand an isometric view, then add the dimensions.
OUTPUT:
 
<img width="703" height="413" alt="image" src="https://github.com/user-attachments/assets/2cc4dc01-9d75-42c5-9c58-998f569ce7df" />


![Uploading image.png…]()



 
RESULT:
Thus the given isometric sketch of the bracket is modelled and drafted using the Fusion 360 tool.

