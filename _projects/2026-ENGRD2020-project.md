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

All of this information is from a short Google search, and must be verified. From my time on CUAir, I have been able to work with aluminum a decent bit. I most commonly used 5052-H32 aluminum, however I recently have begun looking into 6061 aluminum because it is stronger, despite being less bendable. I do not know much about structural steel, so I will use the baseline data from our formula sheet.

The material properties for the 6061 aluminum and structural steel, respectively, are below:

![6061 Material Properties (source: https://www.azom.com/article.aspx?ArticleID=6636)]({{ '/assets/images/6061_material_properties.png' | relative_url }})

![6061 Material Properties (source: Prelim 2 Formula Sheet)]({{ '/assets/images/steel_material_properties.png' | relative_url }})

## Minimum Cross-Section and I calculation

![Minimum Cross-Section]({{ '/assets/images/yield_calc_1.png' | relative_url }})

![Minimum I Value]({{ '/assets/images/buckling_calc_1.png' | relative_url }})

After conducting the buckling calculation, I realized the Warren truss was out of the picture. It had a greater max compressive force and length, mean it required a greater I value. Given it already required more material, it would only be cost-effective if the cross-area was more efficient. However, since the cross-section would not be, I stopped analyzing the Warren truss at this point.

When designing the cross-section, I decided to look at a hollow tube. This would maximize the moment I while minimizing the cross-sectional area. Because the required area was so much less than the required I value, this made sense. I also only analyzed a square tube, to make the equation simplify from bh^3/12 to b^4/12

![Cross-section Drawing]({{ '/assets/images/cross-section_drawing.jpeg' | relative_url }})

I then calculated possible dimensions for the aluminum and steel tube, before finding their buckling and yield FOS.

![Possible Aluminum Dimensions]({{ '/assets/images/aluminum_dimensions.jpeg' | relative_url }})

![Possible Steel Dimensions, Yield FOS]({{ '/assets/images/steel_dimensions_yield_fos.jpeg' | relative_url }})

![Buckling FOS]({{ '/assets/images/buckling_fos.jpeg' | relative_url }})

At this point I stopped pursuing the Howe design. Because Pratt has diagonal beams in tension that resist buckling, and the buckling FOS was relatively low, I wanted to pursue something that would be more safe. 

<br>

# Vertical deflection calculation



**Dimensioned engineering drawing**
**Total structural mass calculation**
**Comparison of design iterations**


# Final design drawing and engineering recommendations

I would recommend building two Pratt truss designs with a hollow square cross-section of outer-diameter 72mm and inner diameter 68.5mm. The total mass would be 51kg per truss, or 102kg total. At a cost of roughly $10/kg (via Google), the total price would be $510. The yield factor of safety would be 12.06 and the buckling factor of safety would be 2.09. Additionally, the deflection would be only 7.84mm compared to the required 15mm. Even though the steel deflects slightly less (3.45mm), it is much heavier at 116kg/truss. Since the question asks to optimize for weight, I decided to use a pratt truss as it was signifcantly lighter.


