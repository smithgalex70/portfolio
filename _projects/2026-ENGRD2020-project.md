---
layout: project
title: ENGRD2020 Bridge Design Project
description: Class project to design a lightweight pedestrian bridge.
technologies:
- 
-
featured: true   # change to true to always show this project on your home page
image: 
imagealt: Final design of bridge.
---

<br>

# Executive Summary and Design Objectives

As part of a class project for ENGRD2020 (Statics and Mechanics of Solids), we were tasked with designing a bridge and truss capable of supporting a distributed load of 30kN.

<br>

# Analysis

There is a 30kN distributed load split between two identical trusses. Each truss carries 15kN. Because the load is on the bridge itself, it can be assumed to be carried by the lower supports. There are 5 pins at the base of each bridge. The interior pins (B, C and D) each carry a load of 3.75kN. The exterior pins (A, E) carry a load of 1.875kN.

The plan to determine an ideal truss geomtry (minimize weight and cost) is organized as follows:
1. Find forces in every member
2. Calculate total length of each truss (sum of all member lengths)
3. Choose material and cross-section (via FOS)
4. Reconsider loads including bridge weight at supports
5. Check factor of safety
6. Calculate vertical deflection
7. Final report


<br>

# Initial Sketches

Each of the three initial bridge designs has 4 3m wide, 2m tall triangles. I looked at a Pratt, Warren and Howe bridge design. 

![Initial Designs]({{ '/assets/images/initial_designs.jpg' | relative_url }})


<br>

# Free-body Diagrams

Below are the three FBDs for the Pratt, Warren and Howe designs.

![Pratt FBD]({{ '/assets/images/pratt_FBD.jpeg' | relative_url }})
![Warren FBD]({{ '/assets/images/warren_FBD.jpeg' | relative_url }})
![Howe FBD]({{ '/assets/images/howe_FBD.jpg' | relative_url }})

<br>

# Complete Member-Force Analysis

Here, I calculated the forces acting on each member of each truss design. 

## Pratt

![Pratt Load Calc 1]({{ '/assets/images/pratt_load_calc1.jpeg' | relative_url }})
![Pratt Load Calc 2]({{ '/assets/images/pratt_load_calc2.jpeg' | relative_url }})
![Pratt Load Calc 3]({{ '/assets/images/pratt_load_calc3.jpeg' | relative_url }})


## Warren

![Warren Load Calc 1]({{ '/assets/images/warren_load_calc1.jpeg' | relative_url }})
![Warren Load Calc 2]({{ '/assets/images/warren_load_calc2.jpeg' | relative_url }})

## Howe

![Howe Load Calc 1]({{ '/assets/images/howe_load_calc1.jpeg' | relative_url }})
![Howe Load Calc 2]({{ '/assets/images/howe_load_calc2.jpeg' | relative_url }})



In this section, I also calculated the total member lengths of each truss. The Pratt and Howe trusses had the same member length of 38.42m, while the Warren had a member length of 41.0m. This indicates that the Warren will cost more per meter due to it requiring more material. 

Additionally, the maximum loads on each truss design are the same, at 11.25kN. This indicates that despite using more material, the Warren truss is likely not more efficient. While I will continue to analyze the Warren truss design, the most efficient is likely the Pratt or Howe.

<br>

# Material Selection

Before I started looking at materials, I looked at what pedestrian bridges are usually made of. From my reading, they are often made of either steel or aluminum. 

Steel is better for longer spanning bridges, heavier loads and cheaper upfront costs. However, aluminum is much more lightweight and has better corrosion resistance (which is good for Ithaca, a snowy environment).

All of this information is from a short Google search, and must be verified. From my time on CUAir, I have been able to work with aluminum a decent bit. I most commonly used 5052-H32 aluminum, however I recently have begun looking into 6061 aluminum because it is stronger, despite being less bendable. I do not know much about structural steel, so I will use the baseline data from our formula sheet. If steel turns out to be a more efficient design choice, I will look into different type.

The material properties for the 6061 aluminum and structural steel, respectively, are below:

![6061 Material Properties (source: https://www.azom.com/article.aspx?ArticleID=6636)]({{ '/assets/images/6061_material_properties.png' | relative_url }})

![6061 Material Properties (source: Prelim 2 Formula Sheet)]({{ '/assets/images/steel_material_properties.png' | relative_url }})


**Dimensioned engineering drawing**
**Material and cross-section selection justification with stress analysis**
**Vertical deflection calculation**
**Total structural mass calculation**
**Comparison of design iterations**
**Final design drawing and engineering recommendations**


