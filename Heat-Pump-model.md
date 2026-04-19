# Heat Pump and Chiller Model based on Carnot + PLR

## Overview
The energy performance of heat pumps and chillers is calculated based on Carnot efficiency and a quadratic function of Part-load ratio. 
Variables, parameters, and underlying model equations are provided below.

---

## 1. Variables and Parameters

**Variables**

- ![eq](https://latex.codecogs.com/svg.latex?T_{\text{src}}): source temperature [°C]  
  (T_air for air models, T_to_src for water models)

- ![eq](https://latex.codecogs.com/svg.latex?T_{\text{use}}): load temperature [°C]  
  (T_to_use)

- ![eq](https://latex.codecogs.com/svg.latex?PLR): part-load ratio (0 < PLR ≤ 1)

---

**Nominal parameters (heating)**

- ![eq](https://latex.codecogs.com/svg.latex?COP_n,\;Q_{n,h},\;T_{src,n,h},\;T_{use,n,h})

**Nominal parameters (cooling)**

- ![eq](https://latex.codecogs.com/svg.latex?EER_n,\;Q_{n,c},\;T_{src,n,c},\;T_{use,n,c})

---

**Model parameters**

- ![eq](https://latex.codecogs.com/svg.latex?\Delta e_h,\;\Delta c_h,\;\Delta e_c,\;\Delta c_c)
- ![eq](https://latex.codecogs.com/svg.latex?p_h,\;r_h,\;p_c,\;r_c)

- ![eq](https://latex.codecogs.com/svg.latex?a_{0,h},\;a_{1,h},\;a_{2,h})
- ![eq](https://latex.codecogs.com/svg.latex?a_{0,h}+a_{1,h}+a_{2,h}=1)

- ![eq](https://latex.codecogs.com/svg.latex?a_{0,c},\;a_{1,c},\;a_{2,c})
- ![eq](https://latex.codecogs.com/svg.latex?a_{0,c}+a_{1,c}+a_{2,c}=1)

---

**Frost parameters (air-source only)**

- ![eq](https://latex.codecogs.com/svg.latex?\alpha_Q,\;\alpha_{COP},\;T_0,\;b)

---

## 2. Heating Mode

![eq](https://latex.codecogs.com/svg.latex?T_{e,h}=T_{src}-\Delta e_h+273.15)

![eq](https://latex.codecogs.com/svg.latex?T_{c,h}=T_{use}+\Delta c_h+273.15)

![eq](https://latex.codecogs.com/svg.latex?\Delta T_h=\max(T_{c,h}-T_{e,h},10))

![eq](https://latex.codecogs.com/svg.latex?F_h=\frac{T_{c,h}}{T_{c,h}-T_{e,h}})

![eq](https://latex.codecogs.com/svg.latex?COP_{max}=COP_n\left(\frac{F_h}{F_{n,h}}\right)^{p_h})

![eq](https://latex.codecogs.com/svg.latex?Q_{max,h}=W_{n,h}\cdot COP_{max,h}\left(\frac{\Delta T_h}{\Delta T_{n,h}}\right)^{r_h})

![eq](https://latex.codecogs.com/svg.latex?\phi_h(PLR)=a_{0,h}+a_{1,h}PLR+a_{2,h}PLR^2)

![eq](https://latex.codecogs.com/svg.latex?S_T(T_{src})=\frac{1}{1+\exp(b(T_{src}-T_0))})

![eq](https://latex.codecogs.com/svg.latex?COP=COP_{max}\cdot\frac{PLR}{\phi_h(PLR)}\cdot(1-\alpha_{COP}S_T(T_{src})))

![eq](https://latex.codecogs.com/svg.latex?Q_h=PLR\cdot Q_{max,h}\cdot(1-\alpha_QS_T(T_{src})))

![eq](https://latex.codecogs.com/svg.latex?W_h=\frac{Q_h}{COP})

---

## 3. Cooling Mode

![eq](https://latex.codecogs.com/svg.latex?T_{e,c}=T_{use}-\Delta e_c+273.15)

![eq](https://latex.codecogs.com/svg.latex?T_{c,c}=T_{src}+\Delta c_c+273.15)

![eq](https://latex.codecogs.com/svg.latex?\Delta T_c=\max(T_{c,c}-T_{e,c},10))

![eq](https://latex.codecogs.com/svg.latex?G_c=\frac{T_{e,c}}{T_{c,c}-T_{e,c}})

![eq](https://latex.codecogs.com/svg.latex?EER_{max}=EER_n\left(\frac{G_c}{G_{n,c}}\right)^{p_c})

![eq](https://latex.codecogs.com/svg.latex?Q_{max,c}=W_{n,c}\cdot EER_{max}\left(\frac{\Delta T_c}{\Delta T_{n,c}}\right)^{r_c})

![eq](https://latex.codecogs.com/svg.latex?\phi_c(PLR)=a_{0,c}+a_{1,c}PLR+a_{2,c}PLR^2)

![eq](https://latex.codecogs.com/svg.latex?EER=EER_{max}\cdot\frac{PLR}{\phi_c(PLR)})

![eq](https://latex.codecogs.com/svg.latex?Q_c=PLR\cdot Q_{max,c})

![eq](https://latex.codecogs.com/svg.latex?W_c=\frac{Q_c}{EER})