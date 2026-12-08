---
layout: project
title: Truss Design Project
description: ENGRD 2020 Final Project
technologies:
  - Truss analysis
  - GitHub
featured: true   # change to true to always show this project on your home page
image: /assets/images/Waddell__A__Truss_Bridge,_Spanning_Lin_Branch_Creek,_Missouri_cropped.jpg
imagealt: Truss FBD
---

>> Cover image credit: Wikipedia *Waddell__A__Truss_Bridge,_Spanning_Lin_Branch_Creek,_Missouri_cropped.jpg*

**Assignment Description:** 
<br> “The Ithaca community is planning to construct a lightweight pedestrian bridge across a narrow gorge. The bridge must support pedestrians safely while minimizing the amount of material used in its construction.” - ENGRD 2020 Portfolio Assignment 

<br>
**<u>Parameter Design specification</u>**
<div style="margin-left: 8%; line-height: 1.4;">
  <strong>Bridge span:</strong> 12 m <br>
  <strong>Truss height:</strong> 2.0–3.0 m <br>
  <strong>Bridge width:</strong> 2.0 m <br>
  <strong>Maximum vertical load:</strong> 30 kN <br>
  <strong>Minimum factor of safety:</strong> 2.0 <br>
  <strong>Maximum allowable vertical deflection:</strong> 25 mm (unit load / virtual work method) <br>
  <strong>Support conditions:</strong> Pin and roller <br>
  <strong>Structural configuration:</strong> Planar, pin-jointed truss
</div>

<br>
I will be proposing a Waddell A truss for my bridge design. I think it looks interesting and is also useful for spanning small distances (as in this scenario). First, I drew a basic Waddell-A design using 12m length and 3m height as my starting criteria. There are two panels of truss, joined with a 2m wide deck. There is a pin at A and a roller at E. 
<img src="{{ '/assets/images/1.png' | relative_url }}" alt="dimensions" style="width: 100%; height: auto;">
Then, using a uniformly distributed load of 30 kN, I was able to calculate the load applied to pins A, B, C, D, and E, as well as the reaction forces at pin A and roller E. The calculations are shown below. Under the 30 kN uniformly distributed load (NOT including weight of the bridge), each of the four bearings carries 7.50 kN upward. The two bearings at each end of one side of the truss therefore carry 15 kN upward together. The horizontal pin reaction is zero. Because the load is applied to a deck, which is attached to the bottom of the truss, the load is transferred to pins A,B,C,D, and E. Each interior floor beam supports 3m of deck length, while the end beams support 1.5m. Due to symmetry, I can find the corresponding forces and equate them (for example, Force @ B = Force @ D). 
<img src="{{ '/assets/images/2.png' | relative_url }}" alt="free body diagram" style="width: 100%; height: auto;">
<img src="{{ '/assets/images/3.png' | relative_url }}" alt="load calculations" style="width: 100%; height: auto;">
Then, using method of joints, I found the force in each member. Once again, I can use symmetry to equate corresponding forces. 
<img src="{{ '/assets/images/4.png' | relative_url }}" alt="method of joints" style="width: 100%; height: auto;">
I chose ASTM A709 Grade 345 steel with the W150 x 13.5 cross section for every truss member. I used the tables in my textbook appendix. 13.5 kg/m was the lightest wide-flange choice, and I figured I could start with the lightest beam choice and see if it met the FS and deflection criteria. 
<img src="{{ '/assets/images/5.png' | relative_url }}" alt="cross section geometry" style="width: 100%; height: auto;">
One side of the truss contains 38.125 meters of steel. At 13.5 kg/m, the two side trusses have a combined mass of about 1029 kg, and weighs 10.098 kN. I added the weight of five 2m steel floor beams and a 100mm thick shortleaf pine deck. Together, the total weight is 23.194 kN. +30 kN of live load gives a total load of 53.194 kN. This estimate excludes any fasteners or bracing, etc. 
<img src="{{ '/assets/images/6.png' | relative_url }}" alt="amount of steel" style="width: 100%; height: auto;">
Under the combined loading, each of the four bearings carry 13.299 kN upward. Below are my calculations for the force applied to each joint, and a FBD. 
<img src="{{ '/assets/images/7.png' | relative_url }}" alt="loading total" style="width: 100%; height: auto;">
I then revisited my method of joints with the updated loading for each pin to find the new force in each member. I will need to find the largest tensile and compressive force in order to calculate the factor of safety. 
<img src="{{ '/assets/images/8.png' | relative_url }}" alt="member forces combined" style="width: 100%; height: auto;">
I checked the bottom members for tensile yielding and AF and HE for compressive yielding. The FS for tension was 29.44. I used an Euler buckling calculation, and divided the buckling load by the actual compressive force to give a FS of 7.09. Both of these FS values are above the required FS of 2. 
<img src="{{ '/assets/images/9.png' | relative_url }}" alt="Factor of safety" style="width: 100%; height: auto;">
To find the vertical displacement fo C, I used the virtual work method to apply a virtual  load of 1kN to C. The reaction forces at A and E are therefore 0.5 kN. I used the unit-load method to to combine the virtual member forces with the actual forces. Then, adding all of the deflections together gave me 1.64 mm of downward deflection, which is much less than the required 25mm limit. 
<img src="{{ '/assets/images/10.png' | relative_url }}" alt="vertical deflection" style="width: 100%; height: auto;">

My original selection of W150 x 13.5 was enough to support the loading. My bridge also met the minimum factor of safety and maximum deflection requirements. 

>> Sources used: I used my textbook appendix in order to get the material properties for steel and timber, as well as the wide flange properties for my beams. I consulted ChatGPT for help on formatting my GitHub website (image insertion, text formatting). My prompt for these requests were "how do I indent my text, how do i embed an image, and how do I bold text on a GitHub markdown file." I also asked "explain the virtual work method." It responded with: 
<img src="{{ '/assets/images/prompt-1.png' | relative_url }}" alt="vertical deflection" style="width: 100%; height: auto;">

