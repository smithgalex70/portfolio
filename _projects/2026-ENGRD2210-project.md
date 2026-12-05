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

The AC system can be modelled as shown below:

Each process causes a change in the 

<table>
  <thead>
    <tr>
      <th style="white-space: nowrap;">State</th>
      <th style="white-space: nowrap;">Description</th>
      <th style="white-space: nowrap;">Pressure (bar)</th>
      <th style="white-space: nowrap;">Temperature (℃)</th>
      <th style="white-space: nowrap;">Enthalpy (kJ/kG)</th>
      <th style="white-space: nowrap;">Entropy (kJ/kG*K)</th>
      <th style="white-space: nowrap;">Specific Volume (m^3/kg)</th>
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

These values were calculated here. 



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
      <th style="white-space: nowrap;">Volumetric Flow Rate (m^3/hr)</th>
      <td>10.19</td>
      <td>11.7</td>
      <td>14.8%</td>
    </tr>
  </tbody>
</table>