# Heat Pump and Chiller Model based on Carnot + PLR

## Overview
The energy performance of heat pumps and chillers is calculated based on Carnot efficiency and a quadratic function of Part-load ratio. 
Variables, parameters, and underlying model equatios are provided below.

## 1. Variables and Parameters

**Variables**

- \( T_{\text{src}} \): source temperature [°C]  
  ( \(T_{\text{air}}\) for air models, \(T_{\text{to\_src}}\) for water models )

- \( T_{\text{use}} \): load temperature [°C]  
  ( \(T_{\text{to\_use}}\) )

- \( \text{PLR} \): part-load ratio \((0 < \text{PLR} \leq 1)\)

---

**Nominal parameters (heating)**

- \( \text{COP}_n \), \( Q_{n,h} \), \( T_{\text{src},n,h} \), \( T_{\text{use},n,h} \)

**Nominal parameters (cooling)**

- \( \text{EER}_n \), \( Q_{n,c} \), \( T_{\text{src},n,c} \), \( T_{\text{use},n,c} \)

---

**Model parameters**

- \( \Delta e_h, \Delta c_h, \Delta e_c, \Delta c_c \)
- \( p_h, r_h, p_c, r_c \)

- \( a_{0,h}, a_{1,h}, a_{2,h} \), with:
  \[
  a_{0,h} + a_{1,h} + a_{2,h} = 1 \tag{1}
  \]

- \( a_{0,c}, a_{1,c}, a_{2,c} \), with:
  \[
  a_{0,c} + a_{1,c} + a_{2,c} = 1 \tag{2}
  \]

---

**Frost parameters (air-source only)**

- \( \alpha_Q, \alpha_{\text{COP}}, T_0, b \)

---

### Parameter Order

**WWHP (water-water heat pump)**

1. \( \Delta e_h \)  
2. \( \Delta c_h \)  
3. \( p_h \)  
4. \( r_h \)  
5. \( a_{0,h} \)  
6. \( a_{1,h} \)

---

**WWHPC (water-water reversible heat pump)**

1. \( \Delta e_h \)  
2. \( \Delta c_h \)  
3. \( p_h \)  
4. \( r_h \)  
5. \( a_{0,h} \)  
6. \( a_{1,h} \)  
7. \( \Delta e_c \)  
8. \( \Delta c_c \)  
9. \( p_c \)  
10. \( r_c \)  
11. \( a_{0,c} \)  
12. \( a_{1,c} \)

---

**ASHPC (air-source reversible heat pump)**

1. \( \Delta e_h \)  
2. \( \Delta c_h \)  
3. \( p_h \)  
4. \( r_h \)  
5. \( a_{0,h} \)  
6. \( a_{1,h} \)  
7. \( \alpha_Q \)  
8. \( \alpha_{\text{COP}} \)  
9. \( T_0 \)  
10. \( b \)  
11. \( \Delta e_c \)  
12. \( \Delta c_c \)  
13. \( p_c \)  
14. \( r_c \)  
15. \( a_{0,c} \)  
16. \( a_{1,c} \)

---

## 2. Heating Mode

\[
T_{e,h} = T_{\text{src}} - \Delta e_h + 273.15 \tag{3}
\]

\[
T_{c,h} = T_{\text{use}} + \Delta c_h + 273.15 \tag{4}
\]

\[
\Delta T_h = \max(T_{c,h} - T_{e,h}, 10) \tag{5}
\]

\[
F_h = \frac{T_{c,h}}{T_{c,h} - T_{e,h}} \tag{6}
\]

\[
\text{COP}_{\max} = \text{COP}_n \left( \frac{F_h}{F_{n,h}} \right)^{p_h} \tag{7}
\]

\[
Q_{\max,h} = W_{n,h} \cdot \text{COP}_{\max,h} \left( \frac{\Delta T_h}{\Delta T_{n,h}} \right)^{r_h} \tag{8}
\]

\[
\phi_h(\text{PLR}) = a_{0,h} + a_{1,h} \cdot \text{PLR} + a_{2,h} \cdot \text{PLR}^2 \tag{9}
\]

\[
S_T(T_{\text{src}}) = \frac{1}{1 + \exp\left(b (T_{\text{src}} - T_0)\right)} \tag{10}
\]

\[
\text{COP} = \text{COP}_{\max} \cdot \frac{\text{PLR}}{\phi_h(\text{PLR})} \cdot \left(1 - \alpha_{\text{COP}} \cdot S_T(T_{\text{src}})\right) \tag{11}
\]

\[
Q_h = \text{PLR} \cdot Q_{\max,h} \cdot \left(1 - \alpha_Q \cdot S_T(T_{\text{src}})\right) \tag{12}
\]

\[
W_h = \frac{Q_h}{\text{COP}} \tag{13}
\]

---

## 3. Cooling Mode

\[
T_{e,c} = T_{\text{use}} - \Delta e_c + 273.15 \tag{14}
\]

\[
T_{c,c} = T_{\text{src}} + \Delta c_c + 273.15 \tag{15}
\]

\[
\Delta T_c = \max(T_{c,c} - T_{e,c}, 10) \tag{16}
\]

\[
G_c = \frac{T_{e,c}}{T_{c,c} - T_{e,c}} \tag{17}
\]

\[
\text{EER}_{\max} = \text{EER}_n \left( \frac{G_c}{G_{n,c}} \right)^{p_c} \tag{18}
\]

\[
Q_{\max,c} = W_{n,c} \cdot \text{EER}_{\max} \cdot \left( \frac{\Delta T_c}{\Delta T_{n,c}} \right)^{r_c} \tag{19}
\]

\[
\phi_c(\text{PLR}) = a_{0,c} + a_{1,c} \cdot \text{PLR} + a_{2,c} \cdot \text{PLR}^2 \tag{20}
\]

\[
\text{EER} = \text{EER}_{\max} \cdot \frac{\text{PLR}}{\phi_c(\text{PLR})} \tag{21}
\]

\[
Q_c = \text{PLR} \cdot Q_{\max,c} \tag{22}
\]

\[
W_c = \frac{Q_c}{\text{EER}} \tag{23}
\]