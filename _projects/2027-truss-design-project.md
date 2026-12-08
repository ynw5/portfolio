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

I will be proposing a Waddell A truss for my bridge design. I think it looks interesting and is also useful for spanning small distances as in this scenario. First I came up with a basic design using 12m length and 3m height as my starting criteria. The deck width is 2m.

<img src="{{ '/assets/images/1.png' | relative_url }}" alt="dimensions" style="width: 100%; height: auto;">

Then, using a uniformly distributed load of 30 kN, I was able to calculate the reaction forces at pins A, B, C, D, and E, as well as the reaction forces at pin A and roller E. The calculations are shown below. 
<br>
Under the 30 kN uniformly distributed load (NOT including weight), each of the four bearings carries 7.50 kN upward. The two bearings at each end of  one side of the truss therefore carry 15 kN upward together. The horizontal pin reaction is zero. Because the load is applied to a deck, which is attached to the bottom of the truss, the load is transferred to pins A,B,C,D, and E.  

<img src="{{ '/assets/images/2.png' | relative_url }}" alt="free body diagram" style="width: 100%; height: auto;">
<img src="{{ '/assets/images/3.png' | relative_url }}" alt="load calculations" style="width: 100%; height: auto;">
<img src="{{ '/assets/images/4.png' | relative_url }}" alt="method of joints" style="width: 100%; height: auto;">
<img src="{{ '/assets/images/5.png' | relative_url }}" alt="cross section geometry" style="width: 100%; height: auto;">
<img src="{{ '/assets/images/6.png' | relative_url }}" alt="amount of steel" style="width: 100%; height: auto;">
<img src="{{ '/assets/images/7.png' | relative_url }}" alt="loading total" style="width: 100%; height: auto;">
<img src="{{ '/assets/images/8.png' | relative_url }}" alt="member forces combined" style="width: 100%; height: auto;">
<img src="{{ '/assets/images/9.png' | relative_url }}" alt="Factor of safety" style="width: 100%; height: auto;">
<img src="{{ '/assets/images/10.png' | relative_url }}" alt="vertical deflection" style="width: 100%; height: auto;">

**Member forces and Factor of Safety**  
**Combined gravity load:** Two side trusses, five floor beams and the timber deck weigh 23.194 kN total. Adding 30 KN of live load gives 53.194 or 13.299 kN per bearing. 


