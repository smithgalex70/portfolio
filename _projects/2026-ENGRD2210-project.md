---
layout: project
title: ENGRD2210 Automobile Air-Conditioning System
description: A project to analyze the different AC design needed when using R-1234yf instead of R-134a.
technologies:
  - 
  - 
featured: true   # change to true to always show this project on your home page
image: /assets/images/ac_model.png
imagealt: Model of the air-conditioning system
---


As a final portfolio project for ENGRD2210, we were tasked with analyzing the effects on an automobile air-conditioning system when you change R-134a to R-1234yf. The redesigned system was also required to provide the same evaporator cooling capacity when operating at the same evaporator temperature. 



<table>
  <thead>
    <tr>
      <th style="white-space: nowrap;">State</th>
      <th style="white-space: nowrap;">Description</th>
      <th style="white-space: nowrap;">Pressure (bar)</th>
      <th style="white-space: nowrap;">Temperature (℃)</th>
      <th style="white-space: nowrap;">Enthalpy (kJ/kg)</th>
      <th style="white-space: nowrap;">Entropy (kJ/kg*K)</th>
      <th style="white-space: nowrap;">Specific Volume (m³/kg)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
      <td>Saturated vapor, compressor inlet </td>
      <td>3.73</td>
      <td>5.00</td>
      <td>366.52</td>
      <td>1.5987</td>
      <td>0.0482</td>
    </tr>
    <tr>
      <td>2s</td>
      <td>Isentropic compressor outlet</td>
      <td>13.02</td>
      <td></td>
      <td>388.6</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>2</td>
      <td>Actual compressor outlet</td>
      <td>13.02</td>
      <td></td>
      <td>395.94</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>3</td>
      <td>Saturated liquid, condenser outlet </td>
      <td>13.02</td>
      <td>50.0</td>
      <td>269.85</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>4</td>
      <td>Expansion-valve outlet</td>
      <td>3.73</td>
      <td></td>
      <td>269.85</td>
      <td></td>
      <td></td>
    </tr>
  </tbody>
</table>


<table>
  <thead>
    <tr>
      <th style="white-space: nowrap;">Gas</th>
      <th style="white-space: nowrap;">R-134a</th>
      <th style="white-space: nowrap;">R-1234yf</th>
      <th style="white-space: nowrap;">Percent Change</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th style="white-space: nowrap;">Refrigeration Effect (kJ/kg)</th>
      <td>129.20</td>
      <td>96.67</td>
      <td>-25.2%%</td>
    </tr>
    <tr>
      <th style="white-space: nowrap;">Mass Flow Rate (kg/s)</th>
      <td>0.05031</td>
      <td>0.0672</td>
      <td>33.6%</td>
    </tr>
    <tr>
      <th style="white-space: nowrap;">Compressor Power (kW)</th>
      <td>1.79</td>
      <td>1.98</td>
      <td>10.6%</td>
    </tr>
    <tr>
      <th style="white-space: nowrap;">Cooling COP</th>
      <td>3.63</td>
      <td>3.29</td>
      <td>-9.37%</td>
    </tr>
    <tr>
      <th style="white-space: nowrap;">Condenser Heat Rejection Rate (kW)</th>
      <td>8.29</td>
      <td>8.48</td>
      <td>2.29%</td>
    </tr>
    <tr>
      <th style="white-space: nowrap;">Volumetric Flow Rate (m³/hr)</th>
      <td>10.19</td>
      <td>11.7</td>
      <td>14.8%</td>
    </tr>
  </tbody>
</table>

All of the calculations are shown below: 

![Part A and B1 Calculations]({{ '/assets/images/A_B1_calcs.jpeg' | relative_url }})
![Part B questions 2, 3]({{ '/assets/images/B23_calcs.jpeg' | relative_url }})
![Part B questions 4, 5]({{ '/assets/images/B45_calcs.jpeg' | relative_url }})
![Part C Calculations]({{ '/assets/images/C_calcs.jpeg' | relative_url }})
![Part D questions 1, 2]({{ '/assets/images/D12_calcs.jpeg' | relative_url }})
![Part D question 4]({{ '/assets/images/D4_calcs.jpeg' | relative_url }})
![Part D questions 5, 6, 7]({{ '/assets/images/D567_calcs.jpeg' | relative_url }})

In order to convert the gas utilized from R-134a to R-1234yf, several changes would need to be made. First, the compressor would need to be able to handle a 33.6% greater mass flow rate. The expansion valve would also need to handle the increase. It would also need to support a 14.8% increase in volumetric flow rate. Assuming the compressor speed and volumetric efficiency remain unchanged (D3), the compressor displacement must also increase by 14.8%. This is because the percentage increase in volumetric flow rate would be equivalent to the percentage increase in displacement. Lastly, the compressor would require a power increase of 10.6%.

While the gas could be theoretically changed from R-134a to R-1234yf, but it would be much less efficient with a 9.37% decrease in COP. It would also require greater power and a much larger compressor in order to handle the increased mass and volumetric flow rate.