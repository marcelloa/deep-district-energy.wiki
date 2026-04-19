# Heat Pump and Chiller Model based on Carnot + PLR

## Overview
The energy performance of heat pumps and chillers is calculated based on Carnot efficiency and a quadratic function of Part-load ratio. 
Variables, parameters, and underlying model equations are provided below.

---

## 1. Variables and Parameters

**Variables**

- ![eq](https://latex.codecogs.com/svg.latex?T_%7B%5Ctext%7Bsrc%7D%7D): source temperature [°C]  
  (T_air for air models, T_to_src for water models)

- ![eq](https://latex.codecogs.com/svg.latex?T_%7B%5Ctext%7Buse%7D%7D): load temperature [°C]  
  (T_to_use)

- ![eq](https://latex.codecogs.com/svg.latex?PLR): part-load ratio (0 < PLR ≤ 1)

---

**Nominal parameters (heating)**

- ![eq](https://latex.codecogs.com/svg.latex?COP_n%2C%5C%3BQ_%7Bn%2Ch%7D%2C%5C%3BT_%7Bsrc%2Cn%2Ch%7D%2C%5C%3BT_%7Buse%2Cn%2Ch%7D)

**Nominal parameters (cooling)**

- ![eq](https://latex.codecogs.com/svg.latex?EER_n%2C%5C%3BQ_%7Bn%2Cc%7D%2C%5C%3BT_%7Bsrc%2Cn%2Cc%7D%2C%5C%3BT_%7Buse%2Cn%2Cc%7D)

---

**Model parameters**

- ![eq](https://latex.codecogs.com/svg.latex?%5CDelta%20e_h%2C%5C%3B%5CDelta%20c_h%2C%5C%3B%5CDelta%20e_c%2C%5C%3B%5CDelta%20c_c)
- ![eq](https://latex.codecogs.com/svg.latex?p_h%2C%5C%3Br_h%2C%5C%3Bp_c%2C%5C%3Br_c)

- ![eq](https://latex.codecogs.com/svg.latex?a_%7B0%2Ch%7D%2C%5C%3Ba_%7B1%2Ch%7D%2C%5C%3Ba_%7B2%2Ch%7D)
- ![eq](https://latex.codecogs.com/svg.latex?a_%7B0%2Ch%7D%2Ba_%7B1%2Ch%7D%2Ba_%7B2%2Ch%7D%3D1)

- ![eq](https://latex.codecogs.com/svg.latex?a_%7B0%2Cc%7D%2C%5C%3Ba_%7B1%2Cc%7D%2C%5C%3Ba_%7B2%2Cc%7D)
- ![eq](https://latex.codecogs.com/svg.latex?a_%7B0%2Cc%7D%2Ba_%7B1%2Cc%7D%2Ba_%7B2%2Cc%7D%3D1)

---

**Frost parameters (air-source only)**

- ![eq](https://latex.codecogs.com/svg.latex?%5Calpha_Q%2C%5C%3B%5Calpha_%7BCOP%7D%2C%5C%3BT_0%2C%5C%3Bb)

---

## 2. Heating Mode

![eq](https://latex.codecogs.com/svg.latex?T_%7Be%2Ch%7D%3DT_%7Bsrc%7D-%5CDelta%20e_h%2B273.15)

![eq](https://latex.codecogs.com/svg.latex?T_%7Bc%2Ch%7D%3DT_%7Buse%7D%2B%5CDelta%20c_h%2B273.15)

![eq](https://latex.codecogs.com/svg.latex?%5CDelta%20T_h%3D%5Cmax(T_%7Bc%2Ch%7D-T_%7Be%2Ch%7D%2C10))

![eq](https://latex.codecogs.com/svg.latex?F_h%3D%5Cfrac%7BT_%7Bc%2Ch%7D%7D%7BT_%7Bc%2Ch%7D-T_%7Be%2Ch%7D%7D)

![eq](https://latex.codecogs.com/svg.latex?COP_%7Bmax%7D%3DCOP_n%5Cleft(%5Cfrac%7BF_h%7D%7BF_%7Bn%2Ch%7D%7D%5Cright)%5E%7Bp_h%7D)

![eq](https://latex.codecogs.com/svg.latex?Q_%7Bmax%2Ch%7D%3DW_%7Bn%2Ch%7D%5Ccdot%20COP_%7Bmax%7D%5Cleft(%5Cfrac%7B%5CDelta%20T_h%7D%7B%5CDelta%20T_%7Bn%2Ch%7D%7D%5Cright)%5E%7Br_h%7D)

![eq](https://latex.codecogs.com/svg.latex?%5Cphi_h(PLR)%3Da_%7B0%2Ch%7D%2Ba_%7B1%2Ch%7DPLR%2Ba_%7B2%2Ch%7DPLR%5E2)

![eq](https://latex.codecogs.com/svg.latex?S_T(T_%7Bsrc%7D)%3D%5Cfrac%7B1%7D%7B1%2B%5Cexp(b(T_%7Bsrc%7D-T_0))%7D)

![eq](https://latex.codecogs.com/svg.latex?COP%3DCOP_%7Bmax%7D%5Ccdot%5Cfrac%7BPLR%7D%7B%5Cphi_h(PLR)%7D%5Ccdot(1-%5Calpha_%7BCOP%7DS_T(T_%7Bsrc%7D)))

![eq](https://latex.codecogs.com/svg.latex?Q_h%3DPLR%5Ccdot%20Q_%7Bmax%2Ch%7D%5Ccdot(1-%5Calpha_QS_T(T_%7Bsrc%7D)))

![eq](https://latex.codecogs.com/svg.latex?W_h%3D%5Cfrac%7BQ_h%7D%7BCOP%7D)

---

## 3. Cooling Mode

![eq](https://latex.codecogs.com/svg.latex?T_%7Be%2Cc%7D%3DT_%7Buse%7D-%5CDelta%20e_c%2B273.15)

![eq](https://latex.codecogs.com/svg.latex?T_%7Bc%2Cc%7D%3DT_%7Bsrc%7D%2B%5CDelta%20c_c%2B273.15)

![eq](https://latex.codecogs.com/svg.latex?%5CDelta%20T_c%3D%5Cmax(T_%7Bc%2Cc%7D-T_%7Be%2Cc%7D%2C10))

![eq](https://latex.codecogs.com/svg.latex?G_c%3D%5Cfrac%7BT_%7Be%2Cc%7D%7D%7BT_%7Bc%2Cc%7D-T_%7Be%2Cc%7D%7D)

![eq](https://latex.codecogs.com/svg.latex?EER_%7Bmax%7D%3DEER_n%5Cleft(%5Cfrac%7BG_c%7D%7BG_%7Bn%2Cc%7D%7D%5Cright)%5E%7Bp_c%7D)

![eq](https://latex.codecogs.com/svg.latex?Q_%7Bmax%2Cc%7D%3DW_%7Bn%2Cc%7D%5Ccdot%20EER_%7Bmax%7D%5Cleft(%5Cfrac%7B%5CDelta%20T_c%7D%7B%5CDelta%20T_%7Bn%2Cc%7D%7D%5Cright)%5E%7Br_c%7D)

![eq](https://latex.codecogs.com/svg.latex?%5Cphi_c(PLR)%3Da_%7B0%2Cc%7D%2Ba_%7B1%2Cc%7DPLR%2Ba_%7B2%2Cc%7DPLR%5E2)

![eq](https://latex.codecogs.com/svg.latex?EER%3DEER_%7Bmax%7D%5Ccdot%5Cfrac%7BPLR%7D%7B%5Cphi_c(PLR)%7D)

![eq](https://latex.codecogs.com/svg.latex?Q_c%3DPLR%5Ccdot%20Q_%7Bmax%2Cc%7D)

![eq](https://latex.codecogs.com/svg.latex?W_c%3D%5Cfrac%7BQ_c%7D%7BEER%7D)