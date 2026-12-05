---
layout: project
title: ENGRD2210 Automobile Air-Conditioning System
description: A project to analyze the different AC design needed when using R-1234yf instead of R-134a.
technologies:
  - 
  - 
featured: true   # change to true to always show this project on your home page
image: /assets/images/spaceship-design.jpg
imagealt: Illustration of a boxy, faceted spacecraft with glowing blue thrusters and portholes, drifting past two moons
---


As a final portfolio project for ENGRD2210, we were tasked with analyzing the effects on an automobile air-conditioning system when you change R-134a to R-1234yf. The redesigned system was also required to provide the same evaporator cooling capacity when operating at
the same evaporator temperature. 

The AC system can be modelled as shown below:

<img src="../assets/images/ac_model.png" alt="Model of the air-conditioning system">

As each process occurs, 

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




<table>
  <thead>
    <tr>
      <th style="white-space: nowrap;">Gas</th>
      <th style="white-space: nowrap;"></th>
      <th style="white-space: nowrap;">Pressure (units)</th>
      <th style="white-space: nowrap;">Temperature (℃)</th>
      <th style="white-space: nowrap;">Enthalpy (kJ/kG)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
      <td>Saturated vapor, compressor inlet </td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>2s</td>
      <td>Isentropic compressor outlet</td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>2</td>
      <td>Actual compressor outlet</td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>3</td>
      <td>Saturated liquid, condenser outlet </td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>4</td>
      <td>Expansion-valve outlet</td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
  </tbody>
</table>