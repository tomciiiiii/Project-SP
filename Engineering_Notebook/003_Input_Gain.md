# III. Input Gain Control

**Project:** Project SP
**Date:** 2026-12-29
**Revision:** 0.6
**Status:** Mathematical verification in progress

---

## 1. Design Objectives

- Provide high input impedance.
- Isolate the input protection circuit
  from the gain control potentiometer.
- Preserve the intended audio signal.
- Provide low output impedance.
- Enable adjustable signal attenuation.
- Minimize noise, offset and distortion.
- Maintain THT implementation.

## 2. Component Values

| Reference | Value | Function |
|---|---|---|
| U1A | OPA2134PA | Unity-gain buffer |
| R4 | 100 Ω | Output isolation |
| R5 | 10 MΩ | Input bias current return |
| RV1 | 10 kΩ LOG | Signal attenuation |
| C3 | 100 nF | Positive rail bypass |
| C4 | 100 nF | Negative rail bypass |
| C5 | 10 µF | Positive rail decoupling |
| C6 | 10 µF | Negative rail decoupling |

## 3. Design Parameters

| Parameter | Value |
|---|---:|
| Positive supply | +12 V |
| Negative supply | -12 V |
| Preliminary supply tolerance | ±5% |
| Maximum intended input | +18 dBu |
| Maximum sinusoidal peak | 8.70596 V |
| Sampling frequency | 26040 Hz |
| Nyquist frequency | 13020 Hz |
| Nominal buffer gain | 1 V/V |

## 4. Mathematical Verification

### 4.1 Voltage Follower Theory

The operational amplifier output voltage
is determined by the differential input
voltage and the open-loop voltage gain.

$$
V_{OUT}=A_{OL}(V_+-V_-)
$$

For a voltage follower configuration:

$$
V_+=V_{IN}
$$

$$
V_-=V_{OUT}
$$

Therefore:

$$
V_{OUT}=A_{OL}(V_{IN}-V_{OUT})
$$

$$
V_{OUT}(1+A_{OL})=A_{OL}V_{IN}
$$

$$
\boxed{A_{CL}=\frac{A_{OL}}{1+A_{OL}}}
$$

For an ideal operational amplifier:

$$
\lim_{A_{OL}\to\infty}A_{CL}=1
$$

#### 4.1.1 Finite Open-Loop Gain

The typical datasheet open-loop voltage
gain of the OPA2134 is 120 dB under
the specified test conditions.

$$
A_{OL}=10^{\frac{120}{20}}
$$
$$
A_{OL}=1 000 000
$$

#### 4.1.2 Closed-Loop Gain

$$
A_{CL}=\frac{A_{OL}}{1+A_{OL}}
$$
$$
A_{CL}=\frac{1 000 000}{1 000 001}
$$
$$
A_{CL}=0,999999
$$

#### 4.1.3 Gain Error

$$
\varepsilon_G=1-A_{CL}
$$

$$
K_{ERR}=(1-A_{CL})\cdot100\%
$$
$$
K_{ERR}=0,0001\%
$$

#### 4.1.4 Output Voltage Error

$$
V_{IN}=8.70596\ \mathrm{V}
$$

$$
V_{OUT}=V_{IN}A_{CL}
$$
$$
V_{OUT}=8,70595129 \ \mathrm{V}
$$

$$
\Delta V=V_{IN}-V_{OUT}
$$
$$
\Delta V=0.000008705951\ \mathrm{V} = 8,705951\ \mathrm{µV}
$$

This simplified model assumes linear
operation and constant open-loop gain.

Frequency dependence, input offset,
bias current, output loading and
common-mode limitations are excluded.

![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system%2C%20%26quot%3Bsystem-ui%26quot%3B%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20sans-serif%22%20font-weight%3D%22430%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb\(26%2C%2028%2C%2031\)%22%20viewBox%3D%220%200%20340%20200%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Cline%20x1%3D%2248%22%20x2%3D%22325%22%20y1%3D%22165%22%20y2%3D%22165%22%20stroke%3D%22currentColor%22%20opacity%3D%22.12%22%2F%3E%3Ctext%20x%3D%2240%22%20y%3D%22169%22%20font-size%3D%2210%22%20text-anchor%3D%22end%22%20fill%3D%22currentColor%22%3E1%3C%2Ftext%3E%3Cline%20x1%3D%2248%22%20x2%3D%22325%22%20y1%3D%22136%22%20y2%3D%22136%22%20stroke%3D%22currentColor%22%20opacity%3D%22.12%22%2F%3E%3Ctext%20x%3D%2240%22%20y%3D%22140%22%20font-size%3D%2210%22%20text-anchor%3D%22end%22%20fill%3D%22currentColor%22%3E10%3C%2Ftext%3E%3Cline%20x1%3D%2248%22%20x2%3D%22325%22%20y1%3D%22107%22%20y2%3D%22107%22%20stroke%3D%22currentColor%22%20opacity%3D%22.12%22%2F%3E%3Ctext%20x%3D%2240%22%20y%3D%22111%22%20font-size%3D%2210%22%20text-anchor%3D%22end%22%20fill%3D%22currentColor%22%3E100%3C%2Ftext%3E%3Cline%20x1%3D%2248%22%20x2%3D%22325%22%20y1%3D%2278%22%20y2%3D%2278%22%20stroke%3D%22currentColor%22%20opacity%3D%22.12%22%2F%3E%3Ctext%20x%3D%2240%22%20y%3D%2282%22%20font-size%3D%2210%22%20text-anchor%3D%22end%22%20fill%3D%22currentColor%22%3E1%2C000%3C%2Ftext%3E%3Cline%20x1%3D%2248%22%20x2%3D%22325%22%20y1%3D%2249%22%20y2%3D%2249%22%20stroke%3D%22currentColor%22%20opacity%3D%22.12%22%2F%3E%3Ctext%20x%3D%2240%22%20y%3D%2253%22%20font-size%3D%2210%22%20text-anchor%3D%22end%22%20fill%3D%22currentColor%22%3E10%2C000%3C%2Ftext%3E%3Cline%20x1%3D%2248%22%20x2%3D%22325%22%20y1%3D%2220%22%20y2%3D%2220%22%20stroke%3D%22currentColor%22%20opacity%3D%22.12%22%2F%3E%3Ctext%20x%3D%2240%22%20y%3D%2224%22%20font-size%3D%2210%22%20text-anchor%3D%22end%22%20fill%3D%22currentColor%22%3E100%2C000%3C%2Ftext%3E%3Ctext%20x%3D%2248%22%20y%3D%22181%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20font-size%3D%2210%22%3E40%3C%2Ftext%3E%3Ctext%20x%3D%22103.4%22%20y%3D%22181%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20font-size%3D%2210%22%3E60%3C%2Ftext%3E%3Ctext%20x%3D%22158.8%22%20y%3D%22181%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20font-size%3D%2210%22%3E80%3C%2Ftext%3E%3Ctext%20x%3D%22214.2%22%20y%3D%22181%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20font-size%3D%2210%22%3E100%3C%2Ftext%3E%3Ctext%20x%3D%22269.6%22%20y%3D%22181%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20font-size%3D%2210%22%3E120%3C%2Ftext%3E%3Ctext%20x%3D%22325%22%20y%3D%22181%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20font-size%3D%2210%22%3E140%3C%2Ftext%3E%3Cpath%20d%3D%22M48%2021.8706364840329%20L50.77%2023.307068342441397%20L53.54%2024.744963392136356%20L56.31%2026.184165029726756%20L59.08%2027.62453317004949%20L61.85%2029.065942553591526%20L64.62%2030.508281217096453%20L67.39%2031.95144911377156%20L70.16%2033.39535687017124%20L72.93%2034.839924667576696%20L75.7%2036.285081236484075%20L78.47%2037.73076295362324%20L81.24000000000001%2039.17691303173511%20L84.00999999999999%2040.623480793121416%20L86.78%2042.070421018737264%20L89.55%2043.51769336531349%20L92.32%2044.96526184367147%20L95.09%2046.41309435202254%20L97.86%2047.86116225862912%20L100.63%2049.30944002874375%20L103.4%2050.75790489123648%20L106.17%2052.20653654077523%20L108.94%2053.65531687183599%20L111.71000000000001%2055.1042297411954%20L114.48%2056.55326075589964%20L117.25%2058.00239708401067%20L120.02%2059.45162728571083%20L122.79%2060.90094116259735%20L125.56%2062.350329623224965%20L128.32999999999998%2063.79978456315885%20L131.1%2065.24929875798234%20L133.87%2066.69886576786959%20L136.64%2068.14847985247938%20L139.41%2069.59813589505951%20L142.18%2071.04782933476945%20L144.95%2072.49755610633437%20L147.72%2073.94731258623958%20L150.49%2075.39709554475824%20L153.26%2076.84690210318207%20L156.03%2078.29672969569181%20L158.8%2079.74657603536527%20L161.57%2081.19643908387505%20L164.34%2082.64631702447582%20L167.11%2084.0962082379248%20L169.88%2085.54611128101719%20L172.65%2086.99602486745326%20L175.42000000000002%2088.44594785078364%20L178.19%2089.89587920920766%20L180.96%2091.34581803202342%20L183.73%2092.79576350755009%20L186.5%2094.24571491236316%20L189.27%2095.69567160169916%20L192.04%2097.14563300090374%20L194.81%2098.59559859780892%20L197.58%20100.04556793593916%20L200.35%20101.49554060845607%20L203.12%20102.94551625276115%20L205.89000000000001%20104.39549454568551%20L208.66%20105.84547519920245%20L211.43%20107.29545795660624%20L214.2%20108.74544258910628%20L216.97%20110.19542889279171%20L219.74%20111.64541668592597%20L222.51%20113.09540580653547%20L225.28%20114.54539611026053%20L228.05%20115.9953874684401%20L230.82%20117.44537976640456%20L233.59%20118.89537290195416%20L236.36%20120.3453667840032%20L239.13%20121.79536133137111%20L241.9%20123.24535647170568%20L244.67%20124.69535214052271%20L247.44%20126.14534828035058%20L250.21%20127.59534483996757%20L252.98%20129.04534177372216%20L255.75%20130.49533904092743%20L258.52%20131.94533660532107%20L261.28999999999996%20133.39533443458424%20L264.06%20134.8453324999127%20L266.83000000000004%20136.2953307756346%20L269.6%20137.7453292388699%20L272.37%20139.19532786922682%20L275.14%20140.64532664853095%20L277.90999999999997%20142.09532556058457%20L280.68%20143.54532459095125%20L283.45%20144.99532372676455%20L286.22%20146.4453229565573%20L288.99%20147.89532227010935%20L291.76%20149.34532165831195%20L294.53%20150.79532111304687%20L297.3%20152.24532062707885%20L300.07%20153.6953201939594%20L302.84000000000003%20155.14531980794123%20L305.61%20156.59531946390223%20L308.38%20158.0453191572771%20L311.15%20159.49531888399716%20L313.92%20160.94531864043614%20L316.69%20162.39531842336217%20L319.46%20163.8453182298948%20L322.23%20165.2953180574668%20L325%20166.74531790379018%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.5%22%20fill%3D%22none%22%2F%3E%3Cline%20x1%3D%22269.6%22%20x2%3D%22269.6%22%20y1%3D%2220%22%20y2%3D%22165%22%20stroke%3D%22currentColor%22%20stroke-dasharray%3D%224%203%22%20opacity%3D%22.4%22%2F%3E%3Ccircle%20cx%3D%22269.6%22%20cy%3D%22137.7453292388699%22%20r%3D%225%22%20fill%3D%22%23E99138%22%2F%3E%3Ctext%20x%3D%228%22%20y%3D%2212%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3E%CE%94V%20\(%C2%B5V%2C%20log\)%3C%2Ftext%3E%3Ctext%20x%3D%22185%22%20y%3D%22197%22%20text-anchor%3D%22middle%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%3EOpen-loop%20gain%20\(dB\)%3C%2Ftext%3E%3C%2Fsvg%3E)
$$
\boxed{A_{OL}=10^6\ \mathrm{V/V}}
$$

$$
\boxed{A_{CL}\approx0.999999000001}
$$

$$
\boxed{K_{ERR}\approx0.0001\%}
$$

$$
\boxed{V_{OUT}\approx8.705951294\ \mathrm{V}}
$$

The output voltage error can also be
derived directly from the finite
open-loop gain.

$$
\Delta V=V_{IN}(1-A_{CL})
$$

$$
\Delta V=V_{IN}\left(1-\frac{A_{OL}}{1+A_{OL}}\right)
$$

$$
\Delta V=\frac{V_{IN}}{1+A_{OL}}
$$

$$
\Delta V=\frac{8.70596}{1000001}
$$

$$
\boxed{\Delta V\approx8.705951\ \mu\mathrm{V}}
$$

#### 4.1.5 Engineering Evaluation

The finite open-loop gain introduces
a small deviation from the ideal
unity-gain transfer characteristic.

Using the typical datasheet open-loop
gain of 120 dB, the calculated relative
gain error is approximately 1 ppm.

This result represents a simplified
static linear model, not the total
operational amplifier accuracy.

Frequency-dependent open-loop gain,
input offset voltage, bias current,
output loading and common-mode
limitations require separate analysis.

### 4.2 Operational Amplifier Characteristics
![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system%2C%20%26quot%3Bsystem-ui%26quot%3B%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20sans-serif%22%20font-weight%3D%22430%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb\(26%2C%2028%2C%2031\)%22%20viewBox%3D%220%200%20340%20220%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Crect%20x%3D%22113%22%20y%3D%2212%22%20width%3D%22114%22%20height%3D%22196%22%20rx%3D%225%22%20fill%3D%22%2325272b%22%20stroke%3D%22%23707278%22%2F%3E%3Cpath%20d%3D%22M155%2012%20A15%2015%200%200%200%20185%2012%22%20fill%3D%22%23898b90%22%2F%3E%3Ccircle%20cx%3D%22127%22%20cy%3D%2227%22%20r%3D%224%22%20fill%3D%22%23a5a6aa%22%2F%3E%3Crect%20x%3D%2290%22%20y%3D%2238%22%20width%3D%2223%22%20height%3D%2216%22%20rx%3D%221%22%20fill%3D%22%23a0a4aa%22%2F%3E%3Ctext%20x%3D%2281%22%20y%3D%2250%22%20text-anchor%3D%22end%22%20fill%3D%22currentColor%22%20font-size%3D%2212%22%3EOUT%20A%3C%2Ftext%3E%3Ctext%20x%3D%22123%22%20y%3D%2250%22%20fill%3D%22%23ddd%22%20font-size%3D%2211%22%3E1%3C%2Ftext%3E%3Crect%20x%3D%2290%22%20y%3D%2284%22%20width%3D%2223%22%20height%3D%2216%22%20rx%3D%221%22%20fill%3D%22%23a0a4aa%22%2F%3E%3Ctext%20x%3D%2281%22%20y%3D%2296%22%20text-anchor%3D%22end%22%20fill%3D%22currentColor%22%20font-size%3D%2212%22%3E%E2%88%92IN%20A%3C%2Ftext%3E%3Ctext%20x%3D%22123%22%20y%3D%2296%22%20fill%3D%22%23ddd%22%20font-size%3D%2211%22%3E2%3C%2Ftext%3E%3Crect%20x%3D%2290%22%20y%3D%22130%22%20width%3D%2223%22%20height%3D%2216%22%20rx%3D%221%22%20fill%3D%22%23a0a4aa%22%2F%3E%3Ctext%20x%3D%2281%22%20y%3D%22142%22%20text-anchor%3D%22end%22%20fill%3D%22currentColor%22%20font-size%3D%2212%22%3E%2BIN%20A%3C%2Ftext%3E%3Ctext%20x%3D%22123%22%20y%3D%22142%22%20fill%3D%22%23ddd%22%20font-size%3D%2211%22%3E3%3C%2Ftext%3E%3Crect%20x%3D%2290%22%20y%3D%22176%22%20width%3D%2223%22%20height%3D%2216%22%20rx%3D%221%22%20fill%3D%22%23a0a4aa%22%2F%3E%3Ctext%20x%3D%2281%22%20y%3D%22188%22%20text-anchor%3D%22end%22%20fill%3D%22%23648de5%22%20font-size%3D%2212%22%3EV%E2%88%92%3C%2Ftext%3E%3Ctext%20x%3D%22123%22%20y%3D%22188%22%20fill%3D%22%23ddd%22%20font-size%3D%2211%22%3E4%3C%2Ftext%3E%3Crect%20x%3D%22227%22%20y%3D%2238%22%20width%3D%2223%22%20height%3D%2216%22%20rx%3D%221%22%20fill%3D%22%23a0a4aa%22%2F%3E%3Ctext%20x%3D%22259%22%20y%3D%2250%22%20fill%3D%22%23E99138%22%20font-size%3D%2212%22%3EV%2B%3C%2Ftext%3E%3Ctext%20x%3D%22217%22%20y%3D%2250%22%20text-anchor%3D%22end%22%20fill%3D%22%23ddd%22%20font-size%3D%2211%22%3E8%3C%2Ftext%3E%3Crect%20x%3D%22227%22%20y%3D%2284%22%20width%3D%2223%22%20height%3D%2216%22%20rx%3D%221%22%20fill%3D%22%23a0a4aa%22%2F%3E%3Ctext%20x%3D%22259%22%20y%3D%2296%22%20fill%3D%22currentColor%22%20font-size%3D%2212%22%3EOUT%20B%3C%2Ftext%3E%3Ctext%20x%3D%22217%22%20y%3D%2296%22%20text-anchor%3D%22end%22%20fill%3D%22%23ddd%22%20font-size%3D%2211%22%3E7%3C%2Ftext%3E%3Crect%20x%3D%22227%22%20y%3D%22130%22%20width%3D%2223%22%20height%3D%2216%22%20rx%3D%221%22%20fill%3D%22%23a0a4aa%22%2F%3E%3Ctext%20x%3D%22259%22%20y%3D%22142%22%20fill%3D%22currentColor%22%20font-size%3D%2212%22%3E%E2%88%92IN%20B%3C%2Ftext%3E%3Ctext%20x%3D%22217%22%20y%3D%22142%22%20text-anchor%3D%22end%22%20fill%3D%22%23ddd%22%20font-size%3D%2211%22%3E6%3C%2Ftext%3E%3Crect%20x%3D%22227%22%20y%3D%22176%22%20width%3D%2223%22%20height%3D%2216%22%20rx%3D%221%22%20fill%3D%22%23a0a4aa%22%2F%3E%3Ctext%20x%3D%22259%22%20y%3D%22188%22%20fill%3D%22currentColor%22%20font-size%3D%2212%22%3E%2BIN%20B%3C%2Ftext%3E%3Ctext%20x%3D%22217%22%20y%3D%22188%22%20text-anchor%3D%22end%22%20fill%3D%22%23ddd%22%20font-size%3D%2211%22%3E5%3C%2Ftext%3E%3Ctext%20x%3D%22170%22%20y%3D%2298%22%20text-anchor%3D%22middle%22%20fill%3D%22%23eee%22%20font-size%3D%2215%22%20font-weight%3D%22bold%22%3EOPA2134%3C%2Ftext%3E%3Ctext%20x%3D%22170%22%20y%3D%22116%22%20text-anchor%3D%22middle%22%20fill%3D%22%23bbb%22%20font-size%3D%2211%22%3EPA%20%C2%B7%20PDIP-8%3C%2Ftext%3E%3Ctext%20x%3D%22170%22%20y%3D%22140%22%20text-anchor%3D%22middle%22%20fill%3D%22%23aaa%22%20font-size%3D%2210%22%3ETOP%20VIEW%3C%2Ftext%3E%3C%2Fsvg%3E)

The selected operational amplifier candidate
is the Texas Instruments OPA2134PA.

- Manufacturer: Texas Instruments
- Device: OPA2134PA
- Architecture: Dual JFET-input amplifier
- Package: PDIP-8
- Datasheet: SBOS058B
- Revision: November 2024

The device is unity-gain stable.

#### 4.2.1 Absolute Maximum Ratings

| Parameter | Limit |
|---|---:|
| Total supply voltage | 36 V |
| Positive input voltage | VCC + 0.5 V |
| Negative input voltage | VEE - 0.5 V |
| Input current | ±10 mA |
| Junction temperature | 150 °C |
| Storage temperature | -55 to +125 °C |

Absolute maximum ratings do not represent
recommended continuous operating conditions.

The internal input protection diodes must
be considered when evaluating compatibility
with the external BAT42 protection network.

#### 4.2.2 Recommended Operating Conditions

| Parameter | Range |
|---|---:|
| Dual supply voltage | ±2.5 to ±18 V |
| Single supply voltage | 5 to 36 V |
| Ambient temperature | -40 to +85 °C |

The total supply voltage is defined as:

$$
V_S=V_{CC}-V_{EE}
$$

##### Nominal Supply Voltage

$$
V_{S,NOM}=12-(-12)
$$
$$
V_{S,NOM}=24V
$$

##### Minimum Supply Voltage

$$
V_{S,MIN}=11.4-(-11.4)
$$
$$
V_{S,MIN}=22.8V
$$

##### Maximum Supply Voltage

$$
V_{S,MAX}=12.6-(-12.6)
$$
$$
V_{S,MAX}=25.2V
$$

##### Supply Voltage Utilization

$$
K_{VS}=\frac{V_{S,MAX}}{36}\cdot100\%
$$
$$
K_{VS}=70\%
$$

The preliminary supply tolerance of ±5%
is inherited from the BRICK 002 analysis.

#### 4.2.3 Electrical Characteristics

| Parameter | Min. | Typ. | Max. |
|---|---:|---:|---:|
| Open-loop gain | 104 dB | 120 dB | - |
| Gain bandwidth product | - | 8 MHz | - |
| Slew rate magnitude | - | 20 V/µs | - |
| Input offset voltage | - | ±1 mV | ±3.5 mV |
| Offset drift | - | ±2 µV/°C | - |
| Input bias current | - | ±5 pA | ±100 pA |
| Input bias current (-40 to +85 °C) | - | - | ±5 nA |
| Input offset current | - | ±2 pA | ±50 pA |
| Voltage noise density (1 kHz) | - | 8 nV/√Hz | - |
| Current noise density (1 kHz) | - | 3 fA/√Hz | - |
| Integrated voltage noise (20 Hz to 20 kHz) | - | 1.2 µVrms | - |
| CMRR | 86 dB | 100 dB | - |
| PSRR | 90 dB | 106 dB | - |
| Quiescent current per amplifier | - | 4 mA | 5 mA |

PDIP-8 thermal reference:

$$
R_{\theta JA}=71\ \mathrm{K/W}
$$

Default electrical characterization
conditions are ±15 V supply, 25 °C
ambient temperature and 2 kΩ load,
unless otherwise specified.

Typical values are not guaranteed limits.

Refer to datasheet sections 5.5 and 5.7
for detailed test conditions.

#### 4.2.4 Minimum Open-Loop Gain Analysis

The datasheet specifies a minimum
open-loop voltage gain of 104 dB under
the stated load and output conditions.

##### 4.2.4.1 Linear Open-Loop Gain

$$
A_{OL,MIN}=10^{\frac{104}{20}}
$$
$$
A_{OL,MIN}=158 489,31924611 \ \mathrm{V/V}
$$

##### 4.2.4.2 Closed-Loop Gain

$$
A_{CL,MIN}=
\frac{A_{OL,MIN}}{1+A_{OL,MIN}}
$$
$$
A_{CL,MIN}=0,99999369 \ \mathrm{V/V}
$$

##### 4.2.4.3 Relative Gain Error

$$
K_{ERR,MIN}=
\frac{100}{1+A_{OL,MIN}}\%
$$
$$
K_{ERR,MIN}=0,00063095 \%
$$

##### 4.2.4.4 Output Voltage Error

$$
\Delta V_{MIN}=
\frac{8.70596}{1+A_{OL,MIN}}
$$
$$
\Delta V_{MIN}=0,00005493 \ \mathrm{V} = 54.93 \ \mathrm{µV}
$$

##### 4.2.4.5 Gain Error Comparison

$$
\Delta V_{TYP}\approx8.705951\ \mu\mathrm{V}
$$

$$
K_{\Delta V}=
\frac{\Delta V_{MIN}}{\Delta V_{TYP}}
$$
$$
K_{\Delta V}= 6,30947728
$$

The minimum-gain analysis remains a
simplified static linear model.

The calculated voltage error excludes
input offset voltage, bias current,
frequency dependence and nonlinear
operation outside the common-mode range.

The datasheet minimum is used as a
reference condition and has not been
verified for the actual ±12 V circuit.

$$
\boxed{V_{S,NOM}=24\ \mathrm{V}}
$$

$$
\boxed{V_{S,MIN}=22.8\ \mathrm{V}}
$$

$$
\boxed{V_{S,MAX}=25.2\ \mathrm{V}}
$$

$$
\boxed{K_{VS}=70\%}
$$

$$
\boxed{A_{OL,MIN}\approx158489.31924611}
$$

$$
\boxed{A_{CL,MIN}\approx0.999993690466}
$$

$$
\boxed{K_{ERR,MIN}\approx0.000630953363\%}
$$

$$
\boxed{\Delta V_{MIN}\approx54.93054744\ \mu\mathrm{V}}
$$

$$
\boxed{K_{\Delta V}\approx6.30953994}
$$

#### 4.2.5 Engineering Evaluation

The maximum assumed total supply voltage
is 25.2 V, corresponding to 70% of the
36 V supply voltage limit.

The remaining voltage margin is:

$$
V_{S,MARGIN}=36-25.2
$$

$$
\boxed{V_{S,MARGIN}=10.8\ \mathrm{V}}
$$

The preliminary supply voltage analysis
does not indicate a supply voltage
rating violation.

However, input common-mode voltage
and output voltage swing must be
evaluated independently.

The finite open-loop gain comparison
produces the following results:

| Parameter | Typical gain | Minimum gain |
|---|---:|---:|
| Open-loop gain | 120 dB | 104 dB |
| Relative gain error | 1 ppm | 6.31 ppm |
| Output voltage error | 8.706 µV | 54.931 µV |

The calculated output voltage error
increases by a factor of approximately
6.31 when the minimum datasheet
open-loop gain is considered.

Intermediate rounding is avoided
to preserve numerical accuracy.

These results represent a simplified
static linear model and do not include:

- Input offset voltage
- Input bias current
- Frequency-dependent open-loop gain
- Temperature-dependent behaviour
- Common-mode limitations
- Output voltage swing limitations
- Supply rail transients

The datasheet reference conditions
have not yet been verified for the
actual ±12 V implementation.

Preliminary mathematical verification
completed.

Final component approval remains pending.
### 4.3 Input Common-Mode Voltage Analysis
![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system%2C%20%26quot%3Bsystem-ui%26quot%3B%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20sans-serif%22%20font-weight%3D%22430%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb\(26%2C%2028%2C%2031\)%22%20viewBox%3D%220%200%20360%20205%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Cg%20fill%3D%22none%22%20stroke%3D%22currentColor%22%20stroke-width%3D%221.6%22%20stroke-linejoin%3D%22round%22%3E%3Cpath%20d%3D%22M140%2036%20V144%20L253%2090%20Z%22%2F%3E%3Cpath%20d%3D%22M30%2063%20H140%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222%22%2F%3E%3Cpath%20d%3D%22M30%20117%20H140%22%20stroke%3D%22%23648de5%22%20stroke-width%3D%222%22%2F%3E%3Cpath%20d%3D%22M253%2090%20H337%22%2F%3E%3Cpath%20d%3D%22M185%2057%20V15%20M185%20123%20V169%22%2F%3E%3Cpath%20d%3D%22M96%2068%20V112%20M91%2075%20L96%2068%20L101%2075%20M91%20105%20L96%20112%20L101%20105%22%20stroke%3D%22%23949494%22%2F%3E%3Ccircle%20cx%3D%2230%22%20cy%3D%2263%22%20r%3D%223%22%2F%3E%3Ccircle%20cx%3D%2230%22%20cy%3D%22117%22%20r%3D%223%22%2F%3E%3C%2Fg%3E%3Cg%20fill%3D%22currentColor%22%20font-size%3D%2212%22%3E%3Ctext%20x%3D%22150%22%20y%3D%2269%22%20font-size%3D%2218%22%3E%2B%3C%2Ftext%3E%3Ctext%20x%3D%22150%22%20y%3D%22123%22%20font-size%3D%2218%22%3E%E2%88%92%3C%2Ftext%3E%3Ctext%20x%3D%22185%22%20y%3D%2294%22%20text-anchor%3D%22middle%22%20font-size%3D%2211%22%3EOPA2134%3C%2Ftext%3E%3Ctext%20x%3D%2230%22%20y%3D%2250%22%20fill%3D%22%23E99138%22%3EV%2B%3C%2Ftext%3E%3Ctext%20x%3D%2230%22%20y%3D%22105%22%20fill%3D%22%23648de5%22%3EV%E2%88%92%3C%2Ftext%3E%3Ctext%20x%3D%2287%22%20y%3D%2294%22%20text-anchor%3D%22end%22%20font-size%3D%2210%22%3EV_DIFF%3C%2Ftext%3E%3Ctext%20x%3D%22185%22%20y%3D%2210%22%20text-anchor%3D%22middle%22%3E%2B12VA%3C%2Ftext%3E%3Ctext%20x%3D%22185%22%20y%3D%22184%22%20text-anchor%3D%22middle%22%3E%E2%88%9212VA%3C%2Ftext%3E%3Ctext%20x%3D%22335%22%20y%3D%2278%22%20text-anchor%3D%22end%22%3EV_OUT%3C%2Ftext%3E%3C%2Fg%3E%3C%2Fsvg%3E)

#### 4.3.1 Common-Mode Voltage Theory

The differential input voltage is defined as:

$$
V_{DIFF}=V_+-V_-
$$

The common-mode input voltage is defined as:

$$
V_{CM}=\frac{V_++V_-}{2}
$$

For a voltage follower operating within
its linear operating region:

$$
V_+=V_{IN}
$$

$$
V_-=V_{OUT}\approx V_{IN}
$$

Therefore:

$$
\boxed{V_{CM}\approx V_{IN}}
$$

A small differential input voltage does
not necessarily indicate that the
operational amplifier is operating
within its common-mode voltage range.

#### 4.3.2 Datasheet Common-Mode Voltage Limits

According to the Texas Instruments
SBOS058B datasheet, Section 5.7:

| Parameter | Value |
|---|---:|
| Lower common-mode limit | VEE + 2.5 V |
| Upper common-mode limit | VCC - 3.5 V |
| Typical range at ±15 V | ±13 V |

The rail-relative common-mode limits
are applied to the ±12 V configuration
as a preliminary engineering model.

The actual operating range at ±12 V
requires further verification.

#### 4.3.3 Nominal Common-Mode Range

##### 4.3.3.1 Lower Common-Mode Limit

$$
V_{CM,LOW,NOM}=V_{EE}+2.5
$$
$$
V_{CM,LOW,NOM}=-12+2.5
$$
$$
V_{CM,LOW,NOM}=-9.5 \ \mathrm{V}
$$

##### 4.3.3.2 Upper Common-Mode Limit

$$
V_{CM,HIGH,NOM}=V_{CC}-3.5
$$
$$
V_{CM,HIGH,NOM}=12-3.5
$$
$$
V_{CM,HIGH,NOM}=8.5 \ \mathrm{V}
$$

##### 4.3.3.3 Common-Mode Window

$$
V_{CM,WINDOW}=
V_{CM,HIGH,NOM}-V_{CM,LOW,NOM}
$$
$$
V_{CM,WINDOW}=18 \ \mathrm{V}
$$

##### 4.3.3.4 Common-Mode Window Center
![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system%2C%20%26quot%3Bsystem-ui%26quot%3B%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20sans-serif%22%20font-weight%3D%22430%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb\(26%2C%2028%2C%2031\)%22%20viewBox%3D%220%200%20350%20180%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Crect%20x%3D%2234%22%20y%3D%2264%22%20width%3D%22282%22%20height%3D%2238%22%20rx%3D%224%22%20fill%3D%22currentColor%22%20opacity%3D%22.06%22%2F%3E%3Crect%20x%3D%2234%22%20y%3D%2264%22%20width%3D%2229.375%22%20height%3D%2238%22%20fill%3D%22%23dc6565%22%20opacity%3D%22.25%22%2F%3E%3Crect%20x%3D%2263.375%22%20y%3D%2264%22%20width%3D%22211.5%22%20height%3D%2238%22%20fill%3D%22%23648de5%22%20opacity%3D%22.23%22%2F%3E%3Crect%20x%3D%22274.875%22%20y%3D%2264%22%20width%3D%2241.125%22%20height%3D%2238%22%20fill%3D%22%23dc6565%22%20opacity%3D%22.25%22%2F%3E%3Cline%20x1%3D%2234%22%20x2%3D%2234%22%20y1%3D%2256%22%20y2%3D%22110%22%20stroke%3D%22currentColor%22%20stroke-dasharray%3D%22none%22%20opacity%3D%22.6%22%2F%3E%3Cline%20x1%3D%2263.375%22%20x2%3D%2263.375%22%20y1%3D%2256%22%20y2%3D%22110%22%20stroke%3D%22currentColor%22%20stroke-dasharray%3D%22none%22%20opacity%3D%22.6%22%2F%3E%3Cline%20x1%3D%22175%22%20x2%3D%22175%22%20y1%3D%2256%22%20y2%3D%22110%22%20stroke%3D%22currentColor%22%20stroke-dasharray%3D%223%203%22%20opacity%3D%22.6%22%2F%3E%3Cline%20x1%3D%22274.875%22%20x2%3D%22274.875%22%20y1%3D%2256%22%20y2%3D%22110%22%20stroke%3D%22currentColor%22%20stroke-dasharray%3D%22none%22%20opacity%3D%22.6%22%2F%3E%3Cline%20x1%3D%22316%22%20x2%3D%22316%22%20y1%3D%2256%22%20y2%3D%22110%22%20stroke%3D%22currentColor%22%20stroke-dasharray%3D%22none%22%20opacity%3D%22.6%22%2F%3E%3Cg%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3E%3Ctext%20x%3D%2234%22%20y%3D%22125%22%20text-anchor%3D%22middle%22%3E%E2%88%9212%20V%3C%2Ftext%3E%3Ctext%20x%3D%22175%22%20y%3D%22125%22%20text-anchor%3D%22middle%22%3E0%20V%3C%2Ftext%3E%3Ctext%20x%3D%22316%22%20y%3D%22125%22%20text-anchor%3D%22middle%22%3E%2B12%20V%3C%2Ftext%3E%3Ctext%20x%3D%2252%22%20y%3D%2248%22%20text-anchor%3D%22middle%22%20fill%3D%22%23dc6565%22%3E2.5%20V%3C%2Ftext%3E%3Ctext%20x%3D%22296%22%20y%3D%2248%22%20text-anchor%3D%22middle%22%20fill%3D%22%23dc6565%22%3E3.5%20V%3C%2Ftext%3E%3Ctext%20x%3D%22170%22%20y%3D%2287%22%20text-anchor%3D%22middle%22%3ECommon-mode%20range%3C%2Ftext%3E%3Ctext%20x%3D%2264%22%20y%3D%22145%22%20text-anchor%3D%22middle%22%20fill%3D%22%23E99138%22%3EV_CM%2CLOW%20%3D%20%3F%3C%2Ftext%3E%3Ctext%20x%3D%22273%22%20y%3D%22145%22%20text-anchor%3D%22middle%22%20fill%3D%22%23E99138%22%3EV_CM%2CHIGH%20%3D%20%3F%3C%2Ftext%3E%3Ctext%20x%3D%22175%22%20y%3D%22173%22%20text-anchor%3D%22middle%22%3ENominal%20symmetrical%20supply%3C%2Ftext%3E%3C%2Fg%3E%3Cpath%20d%3D%22M64%2035%20V28%20H275%20V35%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%221.5%22%20fill%3D%22none%22%2F%3E%3Ctext%20x%3D%22170%22%20y%3D%2218%22%20text-anchor%3D%22middle%22%20fill%3D%22%23E99138%22%20font-size%3D%2212%22%20font-weight%3D%22bold%22%3EV_CM%2CWINDOW%20%3D%20%3F%3C%2Ftext%3E%3C%2Fsvg%3E)

$$
V_{CM,CENTER}=
\frac{V_{CM,HIGH,NOM}+V_{CM,LOW,NOM}}{2}
$$
$$
V_{CM,CENTER}=-0.5 \ \mathrm{V}
$$

#### 4.3.4 Maximum Input Signal Compatibility

The maximum intended sinusoidal peak
voltage is inherited from BRICK 002.

$$
V_{PK}=8.70596\ \mathrm{V}
$$

The full intended input amplitude is
used for preliminary analysis.

Input attenuation, DC offset and
frequency-dependent effects are
excluded at this stage.

##### 4.3.4.1 Positive Common-Mode Margin

$$
M_{CM,+}=V_{CM,HIGH,NOM}-V_{PK}
$$
$$
M_{CM,+}=-0,20596 \ \mathrm{V}
$$

##### 4.3.4.2 Negative Common-Mode Margin

$$
M_{CM,-}=-V_{PK}-V_{CM,LOW,NOM}
$$
$$
M_{CM,-}= 0,79404 \ \mathrm{V}
$$

A negative margin indicates that the
intended input signal exceeds the
evaluated common-mode boundary.

#### 4.3.5 Worst-Case Supply Voltage Analysis

The preliminary supply tolerance
is assumed to be ±5%.

$$
V_{CC,MIN}=11.4\ \mathrm{V}
$$

$$
V_{EE,WC}=-11.4\ \mathrm{V}
$$

##### 4.3.5.1 Worst-Case Common-Mode Limits

$$
V_{CM,LOW,WC}=-11.4+2.5
$$
$$
V_{CM,LOW,WC}=-8,9 \ \mathrm{V}
$$

$$
V_{CM,HIGH,WC}=11.4-3.5
$$
$$
V_{CM,HIGH,WC}=7.9 \ \mathrm{V}
$$

##### 4.3.5.2 Worst-Case Common-Mode Margins
![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system%2C%20%26quot%3Bsystem-ui%26quot%3B%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20sans-serif%22%20font-weight%3D%22430%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb\(26%2C%2028%2C%2031\)%22%20viewBox%3D%220%200%20360%20285%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Cdefs%3E%3CclipPath%20id%3D%22cmPlot%22%3E%3Crect%20x%3D%2255%22%20y%3D%2210%22%20width%3D%22287%22%20height%3D%22250%22%2F%3E%3C%2FclipPath%3E%3C%2Fdefs%3E%3Crect%20x%3D%2255%22%20y%3D%2246.45%22%20width%3D%22287%22%20height%3D%22184.8%22%20fill%3D%22%23648de5%22%20opacity%3D%22.11%22%2F%3E%3Crect%20x%3D%2255%22%20y%3D%2210%22%20width%3D%22287%22%20height%3D%2236.45%22%20fill%3D%22%23dc6565%22%20opacity%3D%22.08%22%2F%3E%3Crect%20x%3D%2255%22%20y%3D%22231.25%22%20width%3D%22287%22%20height%3D%2228.75%22%20fill%3D%22%23dc6565%22%20opacity%3D%22.08%22%2F%3E%3Cline%20x1%3D%2255%22%20x2%3D%22342%22%20y1%3D%2219.5%22%20y2%3D%2219.5%22%20stroke%3D%22%23909090%22%20stroke-dasharray%3D%224%203%22%20opacity%3D%22.65%22%2F%3E%3Ctext%20x%3D%2248%22%20y%3D%2222.5%22%20font-size%3D%2210%22%20text-anchor%3D%22end%22%20fill%3D%22%23909090%22%3E%2B15.0%20V%3C%2Ftext%3E%3Cline%20x1%3D%2255%22%20x2%3D%22342%22%20y1%3D%2246.45%22%20y2%3D%2246.45%22%20stroke%3D%22%23648de5%22%20stroke-dasharray%3D%224%203%22%20opacity%3D%22.65%22%2F%3E%3Ctext%20x%3D%2248%22%20y%3D%2249.45%22%20font-size%3D%2210%22%20text-anchor%3D%22end%22%20fill%3D%22%23648de5%22%3E%2B11.5%20V%3C%2Ftext%3E%3Cline%20x1%3D%2255%22%20x2%3D%22342%22%20y1%3D%22135%22%20y2%3D%22135%22%20stroke%3D%22currentColor%22%20stroke-dasharray%3D%224%203%22%20opacity%3D%22.65%22%2F%3E%3Ctext%20x%3D%2248%22%20y%3D%22138%22%20font-size%3D%2210%22%20text-anchor%3D%22end%22%20fill%3D%22currentColor%22%3E0.0%20V%3C%2Ftext%3E%3Cline%20x1%3D%2255%22%20x2%3D%22342%22%20y1%3D%22231.25%22%20y2%3D%22231.25%22%20stroke%3D%22%23648de5%22%20stroke-dasharray%3D%224%203%22%20opacity%3D%22.65%22%2F%3E%3Ctext%20x%3D%2248%22%20y%3D%22234.25%22%20font-size%3D%2210%22%20text-anchor%3D%22end%22%20fill%3D%22%23648de5%22%3E-12.5%20V%3C%2Ftext%3E%3Cline%20x1%3D%2255%22%20x2%3D%22342%22%20y1%3D%22250.5%22%20y2%3D%22250.5%22%20stroke%3D%22%23909090%22%20stroke-dasharray%3D%224%203%22%20opacity%3D%22.65%22%2F%3E%3Ctext%20x%3D%2248%22%20y%3D%22253.5%22%20font-size%3D%2210%22%20text-anchor%3D%22end%22%20fill%3D%22%23909090%22%3E-15.0%20V%3C%2Ftext%3E%3Cg%20clip-path%3D%22url\(%23cmPlot\)%22%3E%3Cline%20x1%3D%2255%22%20x2%3D%2256.19583333333333%22%20y1%3D%22135%22%20y2%3D%22129.43958009697118%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%2256.19583333333333%22%20x2%3D%2257.391666666666666%22%20y1%3D%22129.43958009697118%22%20y2%3D%22123.89440091839653%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%2257.391666666666666%22%20x2%3D%2258.5875%22%20y1%3D%22123.89440091839653%22%20y2%3D%22118.3796614149638%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%2258.5875%22%20x2%3D%2259.78333333333333%22%20y1%3D%22118.3796614149638%22%20y2%3D%22112.91047710432711%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%2259.78333333333333%22%20x2%3D%2260.979166666666664%22%20y1%3D%22112.91047710432711%22%20y2%3D%22107.50183864052354%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%2260.979166666666664%22%20x2%3D%2262.175%22%20y1%3D%22107.50183864052354%22%20y2%3D%22102.16857072563255%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%2262.175%22%20x2%3D%2263.37083333333334%22%20y1%3D%22102.16857072563255%22%20y2%3D%2296.9252914762979%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%2263.37083333333334%22%20x2%3D%2264.56666666666666%22%20y1%3D%2296.9252914762979%22%20y2%3D%2291.7863723564862%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%2264.56666666666666%22%20x2%3D%2265.7625%22%20y1%3D%2291.7863723564862%22%20y2%3D%2286.76589878630294%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%2265.7625%22%20x2%3D%2266.95833333333333%22%20y1%3D%2286.76589878630294%22%20y2%3D%2281.87763153483516%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%2266.95833333333333%22%20x2%3D%2268.15416666666667%22%20y1%3D%2281.87763153483516%22%20y2%3D%2277.13496900283982%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%2268.15416666666667%22%20x2%3D%2269.35%22%20y1%3D%2277.13496900283982%22%20y2%3D%2272.55091049865871%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%2269.35%22%20x2%3D%2270.54583333333333%22%20y1%3D%2272.55091049865871%22%20y2%3D%2268.1380206080178%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%2270.54583333333333%22%20x2%3D%2271.74166666666667%22%20y1%3D%2268.1380206080178%22%20y2%3D%2263.908394755371106%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%2271.74166666666667%22%20x2%3D%2272.9375%22%20y1%3D%2263.908394755371106%22%20y2%3D%2259.87362605118305%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%2272.9375%22%20x2%3D%2274.13333333333333%22%20y1%3D%2259.87362605118305%22%20y2%3D%2256.04477351601848%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%2274.13333333333333%22%20x2%3D%2275.32916666666667%22%20y1%3D%2256.04477351601848%22%20y2%3D%2252.43233176853599%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%2275.32916666666667%22%20x2%3D%2276.525%22%20y1%3D%2252.43233176853599%22%20y2%3D%2249.04620226046768%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%2276.525%22%20x2%3D%2277.72083333333333%22%20y1%3D%2249.04620226046768%22%20y2%3D%2245.89566613742822%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%2277.72083333333333%22%20x2%3D%2278.91666666666666%22%20y1%3D%2245.89566613742822%22%20y2%3D%2242.98935879993975%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%2278.91666666666666%22%20x2%3D%2280.1125%22%20y1%3D%2242.98935879993975%22%20y2%3D%2240.335246234399406%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%2280.1125%22%20x2%3D%2281.30833333333334%22%20y1%3D%2240.335246234399406%22%20y2%3D%2237.94060317886421%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%2281.30833333333334%22%20x2%3D%2282.50416666666666%22%20y1%3D%2237.94060317886421%22%20y2%3D%2235.811993183499794%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%2282.50416666666666%22%20x2%3D%2283.7%22%20y1%3D%2235.811993183499794%22%20y2%3D%2233.95525062034558%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%2283.7%22%20x2%3D%2284.89583333333334%22%20y1%3D%2233.95525062034558%22%20y2%3D%2232.37546469170658%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%2284.89583333333334%22%20x2%3D%2286.09166666666667%22%20y1%3D%2232.37546469170658%22%20y2%3D%2231.076965481003626%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%2286.09166666666667%22%20x2%3D%2287.2875%22%20y1%3D%2231.076965481003626%22%20y2%3D%2230.063312084315697%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%2287.2875%22%20x2%3D%2288.48333333333333%22%20y1%3D%2230.063312084315697%22%20y2%3D%2229.33728285514492%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%2288.48333333333333%22%20x2%3D%2289.67916666666667%22%20y1%3D%2229.33728285514492%22%20y2%3D%2228.90086778914275%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%2289.67916666666667%22%20x2%3D%2290.875%22%20y1%3D%2228.90086778914275%22%20y2%3D%2228.755263069670292%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%2290.875%22%20x2%3D%2292.07083333333334%22%20y1%3D%2228.755263069670292%22%20y2%3D%2228.90086778914275%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%2292.07083333333334%22%20x2%3D%2293.26666666666667%22%20y1%3D%2228.90086778914275%22%20y2%3D%2229.337282855144906%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%2293.26666666666667%22%20x2%3D%2294.4625%22%20y1%3D%2229.337282855144906%22%20y2%3D%2230.06331208431571%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%2294.4625%22%20x2%3D%2295.65833333333333%22%20y1%3D%2230.06331208431571%22%20y2%3D%2231.076965481003626%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%2295.65833333333333%22%20x2%3D%2296.85416666666667%22%20y1%3D%2231.076965481003626%22%20y2%3D%2232.37546469170658%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%2296.85416666666667%22%20x2%3D%2298.05%22%20y1%3D%2232.37546469170658%22%20y2%3D%2233.955250620345566%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%2298.05%22%20x2%3D%2299.24583333333334%22%20y1%3D%2233.955250620345566%22%20y2%3D%2235.811993183499794%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%2299.24583333333334%22%20x2%3D%22100.44166666666666%22%20y1%3D%2235.811993183499794%22%20y2%3D%2237.940603178864194%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22100.44166666666666%22%20x2%3D%22101.6375%22%20y1%3D%2237.940603178864194%22%20y2%3D%2240.33524623439939%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22101.6375%22%20x2%3D%22102.83333333333333%22%20y1%3D%2240.33524623439939%22%20y2%3D%2242.98935879993974%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22102.83333333333333%22%20x2%3D%22104.02916666666667%22%20y1%3D%2242.98935879993974%22%20y2%3D%2245.89566613742822%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22104.02916666666667%22%20x2%3D%22105.225%22%20y1%3D%2245.89566613742822%22%20y2%3D%2249.04620226046768%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22105.225%22%20x2%3D%22106.42083333333333%22%20y1%3D%2249.04620226046768%22%20y2%3D%2252.43233176853596%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22106.42083333333333%22%20x2%3D%22107.61666666666666%22%20y1%3D%2252.43233176853596%22%20y2%3D%2256.04477351601845%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22107.61666666666666%22%20x2%3D%22108.8125%22%20y1%3D%2256.04477351601845%22%20y2%3D%2259.87362605118304%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22108.8125%22%20x2%3D%22110.00833333333334%22%20y1%3D%2259.87362605118304%22%20y2%3D%2263.908394755371134%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22110.00833333333334%22%20x2%3D%22111.20416666666667%22%20y1%3D%2263.908394755371134%22%20y2%3D%2268.13802060801781%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22111.20416666666667%22%20x2%3D%22112.4%22%20y1%3D%2268.13802060801781%22%20y2%3D%2272.55091049865871%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22112.4%22%20x2%3D%22113.59583333333333%22%20y1%3D%2272.55091049865871%22%20y2%3D%2277.1349690028398%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22113.59583333333333%22%20x2%3D%22114.79166666666667%22%20y1%3D%2277.1349690028398%22%20y2%3D%2281.87763153483516%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22114.79166666666667%22%20x2%3D%22115.9875%22%20y1%3D%2281.87763153483516%22%20y2%3D%2286.76589878630293%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22115.9875%22%20x2%3D%22117.18333333333334%22%20y1%3D%2286.76589878630293%22%20y2%3D%2291.78637235648623%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22117.18333333333334%22%20x2%3D%22118.37916666666666%22%20y1%3D%2291.78637235648623%22%20y2%3D%2296.92529147629786%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22118.37916666666666%22%20x2%3D%22119.575%22%20y1%3D%2296.92529147629786%22%20y2%3D%22102.16857072563252%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22119.575%22%20x2%3D%22120.77083333333333%22%20y1%3D%22102.16857072563252%22%20y2%3D%22107.50183864052352%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22120.77083333333333%22%20x2%3D%22121.96666666666667%22%20y1%3D%22107.50183864052352%22%20y2%3D%22112.91047710432711%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22121.96666666666667%22%20x2%3D%22123.1625%22%20y1%3D%22112.91047710432711%22%20y2%3D%22118.3796614149638%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22123.1625%22%20x2%3D%22124.35833333333333%22%20y1%3D%22118.3796614149638%22%20y2%3D%22123.8944009183965%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22124.35833333333333%22%20x2%3D%22125.55416666666666%22%20y1%3D%22123.8944009183965%22%20y2%3D%22129.43958009697113%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22125.55416666666666%22%20x2%3D%22126.75%22%20y1%3D%22129.43958009697113%22%20y2%3D%22135%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22126.75%22%20x2%3D%22127.94583333333333%22%20y1%3D%22135%22%20y2%3D%22140.5604199030288%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22127.94583333333333%22%20x2%3D%22129.14166666666668%22%20y1%3D%22140.5604199030288%22%20y2%3D%22146.1055990816035%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22129.14166666666668%22%20x2%3D%22130.3375%22%20y1%3D%22146.1055990816035%22%20y2%3D%22151.62033858503617%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22130.3375%22%20x2%3D%22131.53333333333333%22%20y1%3D%22151.62033858503617%22%20y2%3D%22157.08952289567287%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22131.53333333333333%22%20x2%3D%22132.72916666666666%22%20y1%3D%22157.08952289567287%22%20y2%3D%22162.4981613594764%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22132.72916666666666%22%20x2%3D%22133.925%22%20y1%3D%22162.4981613594764%22%20y2%3D%22167.8314292743675%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22133.925%22%20x2%3D%22135.12083333333334%22%20y1%3D%22167.8314292743675%22%20y2%3D%22173.0747085237021%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22135.12083333333334%22%20x2%3D%22136.31666666666666%22%20y1%3D%22173.0747085237021%22%20y2%3D%22178.21362764351375%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22136.31666666666666%22%20x2%3D%22137.5125%22%20y1%3D%22178.21362764351375%22%20y2%3D%22183.23410121369702%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22137.5125%22%20x2%3D%22138.70833333333334%22%20y1%3D%22183.23410121369702%22%20y2%3D%22188.12236846516487%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22138.70833333333334%22%20x2%3D%22139.90416666666667%22%20y1%3D%22188.12236846516487%22%20y2%3D%22192.86503099716018%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22139.90416666666667%22%20x2%3D%22141.1%22%20y1%3D%22192.86503099716018%22%20y2%3D%22197.44908950134126%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22141.1%22%20x2%3D%22142.29583333333332%22%20y1%3D%22197.44908950134126%22%20y2%3D%22201.86197939198217%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22142.29583333333332%22%20x2%3D%22143.49166666666667%22%20y1%3D%22201.86197939198217%22%20y2%3D%22206.0916052446289%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22143.49166666666667%22%20x2%3D%22144.6875%22%20y1%3D%22206.0916052446289%22%20y2%3D%22210.12637394881693%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22144.6875%22%20x2%3D%22145.88333333333333%22%20y1%3D%22210.12637394881693%22%20y2%3D%22213.9552264839815%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22145.88333333333333%22%20x2%3D%22147.07916666666668%22%20y1%3D%22213.9552264839815%22%20y2%3D%22217.56766823146404%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22147.07916666666668%22%20x2%3D%22148.275%22%20y1%3D%22217.56766823146404%22%20y2%3D%22220.95379773953232%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22148.275%22%20x2%3D%22149.47083333333333%22%20y1%3D%22220.95379773953232%22%20y2%3D%22224.1043338625718%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22149.47083333333333%22%20x2%3D%22150.66666666666666%22%20y1%3D%22224.1043338625718%22%20y2%3D%22227.0106412000602%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22150.66666666666666%22%20x2%3D%22151.8625%22%20y1%3D%22227.0106412000602%22%20y2%3D%22229.6647537656006%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22151.8625%22%20x2%3D%22153.05833333333334%22%20y1%3D%22229.6647537656006%22%20y2%3D%22232.0593968211358%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22153.05833333333334%22%20x2%3D%22154.25416666666666%22%20y1%3D%22232.0593968211358%22%20y2%3D%22234.1880068165002%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22154.25416666666666%22%20x2%3D%22155.45%22%20y1%3D%22234.1880068165002%22%20y2%3D%22236.04474937965443%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22155.45%22%20x2%3D%22156.64583333333334%22%20y1%3D%22236.04474937965443%22%20y2%3D%22237.62453530829342%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22156.64583333333334%22%20x2%3D%22157.84166666666667%22%20y1%3D%22237.62453530829342%22%20y2%3D%22238.92303451899636%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22157.84166666666667%22%20x2%3D%22159.0375%22%20y1%3D%22238.92303451899636%22%20y2%3D%22239.93668791568427%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22159.0375%22%20x2%3D%22160.23333333333332%22%20y1%3D%22239.93668791568427%22%20y2%3D%22240.6627171448551%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22160.23333333333332%22%20x2%3D%22161.42916666666667%22%20y1%3D%22240.6627171448551%22%20y2%3D%22241.09913221085725%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22161.42916666666667%22%20x2%3D%22162.625%22%20y1%3D%22241.09913221085725%22%20y2%3D%22241.2447369303297%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22162.625%22%20x2%3D%22163.82083333333333%22%20y1%3D%22241.2447369303297%22%20y2%3D%22241.09913221085725%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22163.82083333333333%22%20x2%3D%22165.01666666666668%22%20y1%3D%22241.09913221085725%22%20y2%3D%22240.6627171448551%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22165.01666666666668%22%20x2%3D%22166.2125%22%20y1%3D%22240.6627171448551%22%20y2%3D%22239.9366879156843%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22166.2125%22%20x2%3D%22167.40833333333333%22%20y1%3D%22239.9366879156843%22%20y2%3D%22238.92303451899636%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22167.40833333333333%22%20x2%3D%22168.60416666666666%22%20y1%3D%22238.92303451899636%22%20y2%3D%22237.62453530829345%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22168.60416666666666%22%20x2%3D%22169.8%22%20y1%3D%22237.62453530829345%22%20y2%3D%22236.04474937965443%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22169.8%22%20x2%3D%22170.99583333333334%22%20y1%3D%22236.04474937965443%22%20y2%3D%22234.1880068165002%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22170.99583333333334%22%20x2%3D%22172.19166666666666%22%20y1%3D%22234.1880068165002%22%20y2%3D%22232.0593968211358%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22172.19166666666666%22%20x2%3D%22173.3875%22%20y1%3D%22232.0593968211358%22%20y2%3D%22229.6647537656006%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22173.3875%22%20x2%3D%22174.58333333333334%22%20y1%3D%22229.6647537656006%22%20y2%3D%22227.01064120006026%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22174.58333333333334%22%20x2%3D%22175.77916666666667%22%20y1%3D%22227.01064120006026%22%20y2%3D%22224.10433386257182%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22175.77916666666667%22%20x2%3D%22176.975%22%20y1%3D%22224.10433386257182%22%20y2%3D%22220.95379773953232%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22176.975%22%20x2%3D%22178.17083333333332%22%20y1%3D%22220.95379773953232%22%20y2%3D%22217.56766823146407%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22178.17083333333332%22%20x2%3D%22179.36666666666667%22%20y1%3D%22217.56766823146407%22%20y2%3D%22213.9552264839815%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22179.36666666666667%22%20x2%3D%22180.5625%22%20y1%3D%22213.9552264839815%22%20y2%3D%22210.126373948817%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22180.5625%22%20x2%3D%22181.75833333333333%22%20y1%3D%22210.126373948817%22%20y2%3D%22206.09160524462897%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22181.75833333333333%22%20x2%3D%22182.95416666666668%22%20y1%3D%22206.09160524462897%22%20y2%3D%22201.86197939198217%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22182.95416666666668%22%20x2%3D%22184.15%22%20y1%3D%22201.86197939198217%22%20y2%3D%22197.44908950134132%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22184.15%22%20x2%3D%22185.34583333333333%22%20y1%3D%22197.44908950134132%22%20y2%3D%22192.86503099716018%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22185.34583333333333%22%20x2%3D%22186.54166666666666%22%20y1%3D%22192.86503099716018%22%20y2%3D%22188.1223684651649%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22186.54166666666666%22%20x2%3D%22187.7375%22%20y1%3D%22188.1223684651649%22%20y2%3D%22183.2341012136971%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22187.7375%22%20x2%3D%22188.93333333333334%22%20y1%3D%22183.2341012136971%22%20y2%3D%22178.2136276435138%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22188.93333333333334%22%20x2%3D%22190.12916666666666%22%20y1%3D%22178.2136276435138%22%20y2%3D%22173.07470852370216%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22190.12916666666666%22%20x2%3D%22191.325%22%20y1%3D%22173.07470852370216%22%20y2%3D%22167.83142927436748%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22191.325%22%20x2%3D%22192.52083333333334%22%20y1%3D%22167.83142927436748%22%20y2%3D%22162.49816135947646%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22192.52083333333334%22%20x2%3D%22193.71666666666667%22%20y1%3D%22162.49816135947646%22%20y2%3D%22157.08952289567293%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22193.71666666666667%22%20x2%3D%22194.9125%22%20y1%3D%22157.08952289567293%22%20y2%3D%22151.62033858503622%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22194.9125%22%20x2%3D%22196.10833333333332%22%20y1%3D%22151.62033858503622%22%20y2%3D%22146.10559908160357%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22196.10833333333332%22%20x2%3D%22197.30416666666667%22%20y1%3D%22146.10559908160357%22%20y2%3D%22140.5604199030288%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22197.30416666666667%22%20x2%3D%22198.5%22%20y1%3D%22140.5604199030288%22%20y2%3D%22135.00000000000003%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22198.5%22%20x2%3D%22199.69583333333333%22%20y1%3D%22135.00000000000003%22%20y2%3D%22129.43958009697127%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22199.69583333333333%22%20x2%3D%22200.89166666666665%22%20y1%3D%22129.43958009697127%22%20y2%3D%22123.89440091839658%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22200.89166666666665%22%20x2%3D%22202.08749999999998%22%20y1%3D%22123.89440091839658%22%20y2%3D%22118.37966141496393%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22202.08749999999998%22%20x2%3D%22203.28333333333336%22%20y1%3D%22118.37966141496393%22%20y2%3D%22112.9104771043271%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22203.28333333333336%22%20x2%3D%22204.47916666666669%22%20y1%3D%22112.9104771043271%22%20y2%3D%22107.50183864052352%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22204.47916666666669%22%20x2%3D%22205.675%22%20y1%3D%22107.50183864052352%22%20y2%3D%22102.16857072563256%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22205.675%22%20x2%3D%22206.87083333333334%22%20y1%3D%22102.16857072563256%22%20y2%3D%2296.9252914762979%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22206.87083333333334%22%20x2%3D%22208.06666666666666%22%20y1%3D%2296.9252914762979%22%20y2%3D%2291.78637235648625%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22208.06666666666666%22%20x2%3D%22209.2625%22%20y1%3D%2291.78637235648625%22%20y2%3D%2286.76589878630296%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22209.2625%22%20x2%3D%22210.45833333333331%22%20y1%3D%2286.76589878630296%22%20y2%3D%2281.87763153483522%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22210.45833333333331%22%20x2%3D%22211.65416666666664%22%20y1%3D%2281.87763153483522%22%20y2%3D%2277.13496900283985%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22211.65416666666664%22%20x2%3D%22212.85000000000002%22%20y1%3D%2277.13496900283985%22%20y2%3D%2272.55091049865867%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22212.85000000000002%22%20x2%3D%22214.04583333333335%22%20y1%3D%2272.55091049865867%22%20y2%3D%2268.1380206080178%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22214.04583333333335%22%20x2%3D%22215.24166666666667%22%20y1%3D%2268.1380206080178%22%20y2%3D%2263.90839475537108%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22215.24166666666667%22%20x2%3D%22216.4375%22%20y1%3D%2263.90839475537108%22%20y2%3D%2259.87362605118307%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22216.4375%22%20x2%3D%22217.63333333333333%22%20y1%3D%2259.87362605118307%22%20y2%3D%2256.04477351601852%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22217.63333333333333%22%20x2%3D%22218.82916666666665%22%20y1%3D%2256.04477351601852%22%20y2%3D%2252.43233176853602%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22218.82916666666665%22%20x2%3D%22220.02499999999998%22%20y1%3D%2252.43233176853602%22%20y2%3D%2249.04620226046775%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22220.02499999999998%22%20x2%3D%22221.22083333333336%22%20y1%3D%2249.04620226046775%22%20y2%3D%2245.89566613742821%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22221.22083333333336%22%20x2%3D%22222.41666666666669%22%20y1%3D%2245.89566613742821%22%20y2%3D%2242.98935879993974%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22222.41666666666669%22%20x2%3D%22223.6125%22%20y1%3D%2242.98935879993974%22%20y2%3D%2240.33524623439942%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22223.6125%22%20x2%3D%22224.80833333333334%22%20y1%3D%2240.33524623439942%22%20y2%3D%2237.94060317886421%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22224.80833333333334%22%20x2%3D%22226.00416666666666%22%20y1%3D%2237.94060317886421%22%20y2%3D%2235.81199318349981%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22226.00416666666666%22%20x2%3D%22227.2%22%20y1%3D%2235.81199318349981%22%20y2%3D%2233.95525062034558%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22227.2%22%20x2%3D%22228.39583333333331%22%20y1%3D%2233.95525062034558%22%20y2%3D%2232.3754646917066%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22228.39583333333331%22%20x2%3D%22229.59166666666664%22%20y1%3D%2232.3754646917066%22%20y2%3D%2231.076965481003654%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22229.59166666666664%22%20x2%3D%22230.78750000000002%22%20y1%3D%2231.076965481003654%22%20y2%3D%2230.063312084315697%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22230.78750000000002%22%20x2%3D%22231.98333333333335%22%20y1%3D%2230.063312084315697%22%20y2%3D%2229.33728285514492%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22231.98333333333335%22%20x2%3D%22233.17916666666667%22%20y1%3D%2229.33728285514492%22%20y2%3D%2228.900867789142737%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22233.17916666666667%22%20x2%3D%22234.375%22%20y1%3D%2228.900867789142737%22%20y2%3D%2228.755263069670292%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22234.375%22%20x2%3D%22235.57083333333333%22%20y1%3D%2228.755263069670292%22%20y2%3D%2228.900867789142737%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22235.57083333333333%22%20x2%3D%22236.76666666666665%22%20y1%3D%2228.900867789142737%22%20y2%3D%2229.337282855144906%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22236.76666666666665%22%20x2%3D%22237.96249999999998%22%20y1%3D%2229.337282855144906%22%20y2%3D%2230.063312084315683%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22237.96249999999998%22%20x2%3D%22239.15833333333336%22%20y1%3D%2230.063312084315683%22%20y2%3D%2231.076965481003654%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22239.15833333333336%22%20x2%3D%22240.35416666666669%22%20y1%3D%2231.076965481003654%22%20y2%3D%2232.37546469170657%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22240.35416666666669%22%20x2%3D%22241.55%22%20y1%3D%2232.37546469170657%22%20y2%3D%2233.955250620345566%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22241.55%22%20x2%3D%22242.74583333333334%22%20y1%3D%2233.955250620345566%22%20y2%3D%2235.811993183499794%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22242.74583333333334%22%20x2%3D%22243.94166666666666%22%20y1%3D%2235.811993183499794%22%20y2%3D%2237.94060317886422%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22243.94166666666666%22%20x2%3D%22245.1375%22%20y1%3D%2237.94060317886422%22%20y2%3D%2240.33524623439935%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22245.1375%22%20x2%3D%22246.33333333333331%22%20y1%3D%2240.33524623439935%22%20y2%3D%2242.98935879993971%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22246.33333333333331%22%20x2%3D%22247.52916666666664%22%20y1%3D%2242.98935879993971%22%20y2%3D%2245.89566613742818%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22247.52916666666664%22%20x2%3D%22248.72500000000002%22%20y1%3D%2245.89566613742818%22%20y2%3D%2249.04620226046765%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22248.72500000000002%22%20x2%3D%22249.92083333333335%22%20y1%3D%2249.04620226046765%22%20y2%3D%2252.432331768535974%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22249.92083333333335%22%20x2%3D%22251.11666666666667%22%20y1%3D%2252.432331768535974%22%20y2%3D%2256.04477351601848%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22251.11666666666667%22%20x2%3D%22252.3125%22%20y1%3D%2256.04477351601848%22%20y2%3D%2259.87362605118295%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22252.3125%22%20x2%3D%22253.50833333333333%22%20y1%3D%2259.87362605118295%22%20y2%3D%2263.908394755371035%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22253.50833333333333%22%20x2%3D%22254.70416666666665%22%20y1%3D%2263.908394755371035%22%20y2%3D%2268.13802060801775%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22254.70416666666665%22%20x2%3D%22255.89999999999998%22%20y1%3D%2268.13802060801775%22%20y2%3D%2272.55091049865868%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22255.89999999999998%22%20x2%3D%22257.09583333333336%22%20y1%3D%2272.55091049865868%22%20y2%3D%2277.13496900283982%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22257.09583333333336%22%20x2%3D%22258.2916666666667%22%20y1%3D%2277.13496900283982%22%20y2%3D%2281.87763153483516%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22258.2916666666667%22%20x2%3D%22259.4875%22%20y1%3D%2281.87763153483516%22%20y2%3D%2286.76589878630298%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22259.4875%22%20x2%3D%22260.68333333333334%22%20y1%3D%2286.76589878630298%22%20y2%3D%2291.7863723564861%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22260.68333333333334%22%20x2%3D%22261.87916666666666%22%20y1%3D%2291.7863723564861%22%20y2%3D%2296.92529147629784%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22261.87916666666666%22%20x2%3D%22263.075%22%20y1%3D%2296.92529147629784%22%20y2%3D%22102.16857072563249%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22263.075%22%20x2%3D%22264.2708333333333%22%20y1%3D%22102.16857072563249%22%20y2%3D%22107.50183864052354%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22264.2708333333333%22%20x2%3D%22265.46666666666664%22%20y1%3D%22107.50183864052354%22%20y2%3D%22112.91047710432696%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22265.46666666666664%22%20x2%3D%22266.6625%22%20y1%3D%22112.91047710432696%22%20y2%3D%22118.37966141496386%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22266.6625%22%20x2%3D%22267.85833333333335%22%20y1%3D%22118.37966141496386%22%20y2%3D%22123.89440091839661%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22267.85833333333335%22%20x2%3D%22269.0541666666667%22%20y1%3D%22123.89440091839661%22%20y2%3D%22129.43958009697113%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22269.0541666666667%22%20x2%3D%22270.25%22%20y1%3D%22129.43958009697113%22%20y2%3D%22134.99999999999997%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22270.25%22%20x2%3D%22271.4458333333333%22%20y1%3D%22134.99999999999997%22%20y2%3D%22140.56041990302882%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22271.4458333333333%22%20x2%3D%22272.64166666666665%22%20y1%3D%22140.56041990302882%22%20y2%3D%22146.10559908160332%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22272.64166666666665%22%20x2%3D%22273.8375%22%20y1%3D%22146.10559908160332%22%20y2%3D%22151.62033858503605%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22273.8375%22%20x2%3D%22275.03333333333336%22%20y1%3D%22151.62033858503605%22%20y2%3D%22157.08952289567299%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22275.03333333333336%22%20x2%3D%22276.2291666666667%22%20y1%3D%22157.08952289567299%22%20y2%3D%22162.4981613594764%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22276.2291666666667%22%20x2%3D%22277.425%22%20y1%3D%22162.4981613594764%22%20y2%3D%22167.83142927436742%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22277.425%22%20x2%3D%22278.62083333333334%22%20y1%3D%22167.83142927436742%22%20y2%3D%22173.0747085237021%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22278.62083333333334%22%20x2%3D%22279.81666666666666%22%20y1%3D%22173.0747085237021%22%20y2%3D%22178.21362764351383%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22279.81666666666666%22%20x2%3D%22281.0125%22%20y1%3D%22178.21362764351383%22%20y2%3D%22183.23410121369693%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22281.0125%22%20x2%3D%22282.2083333333333%22%20y1%3D%22183.23410121369693%22%20y2%3D%22188.12236846516475%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22282.2083333333333%22%20x2%3D%22283.40416666666664%22%20y1%3D%22188.12236846516475%22%20y2%3D%22192.86503099716012%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22283.40416666666664%22%20x2%3D%22284.6%22%20y1%3D%22192.86503099716012%22%20y2%3D%22197.44908950134126%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22284.6%22%20x2%3D%22285.79583333333335%22%20y1%3D%22197.44908950134126%22%20y2%3D%22201.86197939198217%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22285.79583333333335%22%20x2%3D%22286.9916666666667%22%20y1%3D%22201.86197939198217%22%20y2%3D%22206.0916052446289%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22286.9916666666667%22%20x2%3D%22288.1875%22%20y1%3D%22206.0916052446289%22%20y2%3D%22210.126373948817%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22288.1875%22%20x2%3D%22289.3833333333333%22%20y1%3D%22210.126373948817%22%20y2%3D%22213.95522648398145%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22289.3833333333333%22%20x2%3D%22290.57916666666665%22%20y1%3D%22213.95522648398145%22%20y2%3D%22217.56766823146398%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22290.57916666666665%22%20x2%3D%22291.775%22%20y1%3D%22217.56766823146398%22%20y2%3D%22220.9537977395323%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22291.775%22%20x2%3D%22292.97083333333336%22%20y1%3D%22220.9537977395323%22%20y2%3D%22224.10433386257176%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22292.97083333333336%22%20x2%3D%22294.1666666666667%22%20y1%3D%22224.10433386257176%22%20y2%3D%22227.01064120006026%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22294.1666666666667%22%20x2%3D%22295.3625%22%20y1%3D%22227.01064120006026%22%20y2%3D%22229.6647537656006%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22295.3625%22%20x2%3D%22296.55833333333334%22%20y1%3D%22229.6647537656006%22%20y2%3D%22232.05939682113575%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22296.55833333333334%22%20x2%3D%22297.75416666666666%22%20y1%3D%22232.05939682113575%22%20y2%3D%22234.1880068165002%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22297.75416666666666%22%20x2%3D%22298.95%22%20y1%3D%22234.1880068165002%22%20y2%3D%22236.0447493796544%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22298.95%22%20x2%3D%22300.1458333333333%22%20y1%3D%22236.0447493796544%22%20y2%3D%22237.6245353082934%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22300.1458333333333%22%20x2%3D%22301.34166666666664%22%20y1%3D%22237.6245353082934%22%20y2%3D%22238.92303451899633%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22301.34166666666664%22%20x2%3D%22302.5375%22%20y1%3D%22238.92303451899633%22%20y2%3D%22239.9366879156843%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22302.5375%22%20x2%3D%22303.73333333333335%22%20y1%3D%22239.9366879156843%22%20y2%3D%22240.6627171448551%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22303.73333333333335%22%20x2%3D%22304.9291666666667%22%20y1%3D%22240.6627171448551%22%20y2%3D%22241.09913221085725%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22304.9291666666667%22%20x2%3D%22306.125%22%20y1%3D%22241.09913221085725%22%20y2%3D%22241.2447369303297%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22306.125%22%20x2%3D%22307.3208333333333%22%20y1%3D%22241.2447369303297%22%20y2%3D%22241.09913221085725%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22307.3208333333333%22%20x2%3D%22308.51666666666665%22%20y1%3D%22241.09913221085725%22%20y2%3D%22240.6627171448551%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22308.51666666666665%22%20x2%3D%22309.7125%22%20y1%3D%22240.6627171448551%22%20y2%3D%22239.93668791568433%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22309.7125%22%20x2%3D%22310.90833333333336%22%20y1%3D%22239.93668791568433%22%20y2%3D%22238.92303451899636%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22310.90833333333336%22%20x2%3D%22312.1041666666667%22%20y1%3D%22238.92303451899636%22%20y2%3D%22237.62453530829345%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22312.1041666666667%22%20x2%3D%22313.3%22%20y1%3D%22237.62453530829345%22%20y2%3D%22236.04474937965443%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22313.3%22%20x2%3D%22314.49583333333334%22%20y1%3D%22236.04474937965443%22%20y2%3D%22234.1880068165002%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22314.49583333333334%22%20x2%3D%22315.69166666666666%22%20y1%3D%22234.1880068165002%22%20y2%3D%22232.0593968211358%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22315.69166666666666%22%20x2%3D%22316.8875%22%20y1%3D%22232.0593968211358%22%20y2%3D%22229.66475376560066%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22316.8875%22%20x2%3D%22318.0833333333333%22%20y1%3D%22229.66475376560066%22%20y2%3D%22227.0106412000603%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22318.0833333333333%22%20x2%3D%22319.27916666666664%22%20y1%3D%22227.0106412000603%22%20y2%3D%22224.10433386257182%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22319.27916666666664%22%20x2%3D%22320.475%22%20y1%3D%22224.10433386257182%22%20y2%3D%22220.95379773953235%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22320.475%22%20x2%3D%22321.67083333333335%22%20y1%3D%22220.95379773953235%22%20y2%3D%22217.56766823146404%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22321.67083333333335%22%20x2%3D%22322.8666666666667%22%20y1%3D%22217.56766823146404%22%20y2%3D%22213.9552264839815%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22322.8666666666667%22%20x2%3D%22324.0625%22%20y1%3D%22213.9552264839815%22%20y2%3D%22210.12637394881705%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22324.0625%22%20x2%3D%22325.2583333333333%22%20y1%3D%22210.12637394881705%22%20y2%3D%22206.09160524462897%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22325.2583333333333%22%20x2%3D%22326.45416666666665%22%20y1%3D%22206.09160524462897%22%20y2%3D%22201.86197939198226%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22326.45416666666665%22%20x2%3D%22327.65%22%20y1%3D%22201.86197939198226%22%20y2%3D%22197.44908950134132%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22327.65%22%20x2%3D%22328.84583333333336%22%20y1%3D%22197.44908950134132%22%20y2%3D%22192.8650309971602%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22328.84583333333336%22%20x2%3D%22330.0416666666667%22%20y1%3D%22192.8650309971602%22%20y2%3D%22188.12236846516484%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22330.0416666666667%22%20x2%3D%22331.2375%22%20y1%3D%22188.12236846516484%22%20y2%3D%22183.23410121369702%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22331.2375%22%20x2%3D%22332.43333333333334%22%20y1%3D%22183.23410121369702%22%20y2%3D%22178.21362764351392%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22332.43333333333334%22%20x2%3D%22333.62916666666666%22%20y1%3D%22178.21362764351392%22%20y2%3D%22173.07470852370218%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22333.62916666666666%22%20x2%3D%22334.825%22%20y1%3D%22173.07470852370218%22%20y2%3D%22167.8314292743675%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22334.825%22%20x2%3D%22336.0208333333333%22%20y1%3D%22167.8314292743675%22%20y2%3D%22162.49816135947648%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22336.0208333333333%22%20x2%3D%22337.21666666666664%22%20y1%3D%22162.49816135947648%22%20y2%3D%22157.08952289567307%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22337.21666666666664%22%20x2%3D%22338.4125%22%20y1%3D%22157.08952289567307%22%20y2%3D%22151.62033858503614%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22338.4125%22%20x2%3D%22339.60833333333335%22%20y1%3D%22151.62033858503614%22%20y2%3D%22146.1055990816034%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22339.60833333333335%22%20x2%3D%22340.8041666666667%22%20y1%3D%22146.1055990816034%22%20y2%3D%22140.5604199030289%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22340.8041666666667%22%20x2%3D%22342%22%20y1%3D%22140.5604199030289%22%20y2%3D%22135.00000000000006%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.4%22%20stroke-linecap%3D%22round%22%2F%3E%3C%2Fg%3E%3Ctext%20x%3D%22198%22%20y%3D%22279%22%20font-size%3D%2211%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3ETime%20%E2%86%92%3C%2Ftext%3E%3C%2Fsvg%3E)

$$
M_{CM,+,WC}=V_{CM,HIGH,WC}-V_{PK}
$$
$$
M_{CM,+,WC}=-0,80596 \ \mathrm{V}
$$

$$
M_{CM,-,WC}=-V_{PK}-V_{CM,LOW,WC}
$$
$$
M_{CM,-,WC}=0,19404 \ \mathrm {V}
$$

This model evaluates supply voltage
tolerance only.

Temperature variation, device variation,
DC offset and supply transients require
separate consideration.

#### 4.3.6 Maximum Permissible Input Level

For a symmetrical sinusoidal signal
without DC offset:

$$
V_{PK,CM}=
\min(V_{CM,HIGH},|V_{CM,LOW}|)
$$
$$
V_{PK,CM-NOM}= 8.5 \ \mathrm{V}
$$

$$
V_{PK,CM-WC}= 7.9 \ \mathrm{V}
$$

The corresponding RMS voltage is:

$$
V_{RMS,CM-NOM}=\frac{V_{PK,CM-NOM}}{\sqrt{2}}
$$
$$
V_{RMS,CM-NOM}=6,01040764 \ \mathrm{V}
$$
$$
V_{RMS,CM-WC}=\frac{V_{PK,CM-WC}}{\sqrt{2}}
$$
$$
V_{RMS,CM-WC}=5,58614357 \ \mathrm {V}
$$

The equivalent input level is:
##### 4.3.6.1 Nominal Input Level Limit
$$
L_{CM-NOM}=20\log_{10}
\left(\frac{V_{RMS,CM-NOM}}{0.775}\right)
$$
$$
L_{CM-NOM}=20\log_{10}
\left(7,7553647\right)
$$
$$
L_{CM-NOM}=17,79204451 \ \mathrm{dBu}
$$

##### 4.3.6.2 Worst-Case Input Level Limit
$$
L_{CM-WC}=20\log_{10}
\left(\frac{V_{RMS,CM-WC}}{0.775}\right)
$$
$$
L_{CM-WC}=20\log_{10}
\left(7,20792719\right)
$$
$$
L_{CM-WC}=17,15620782 \ \mathrm{dBu}
$$




The calculated input levels represent
theoretical common-mode boundaries.

They do not represent guaranteed
distortion-free operating levels.

#### 4.3.7 Minimum Required Supply Voltage

##### 4.3.7.1 Positive Supply Requirement

$$
V_{CC,REQ}=V_{PK}+3.5
$$
$$
V_{CC,REQ}=12,20596 \ \mathrm{V}
$$

##### 4.3.7.2 Negative Supply Requirement

$$
|V_{EE,REQ}|=V_{PK}+2.5
$$
$$
|V_{EE,REQ}|=11,20596 \ \mathrm {V}
$$

##### 4.3.7.3 Symmetrical Supply Requirement

$$
V_{RAIL,REQ}=
\max(V_{CC,REQ},|V_{EE,REQ}|)
$$
$$V_{RAIL,REQ} = \max(12,20596\ \mathrm{V}, \ 11,20596\ \mathrm{V}) = \mathbf{12,20596\ \mathrm{V}}
$$

##### 4.3.7.4 Supply Tolerance Compensation

$$
V_{RAIL,NOM,REQ}=
\frac{V_{RAIL,REQ}}{0.95}
$$
$$
V_{RAIL,NOM,REQ}=12,84837895 \ \mathrm{V}
$$

The calculated supply requirement
represents a preliminary theoretical
minimum without additional headroom.

Final supply voltage selection must
also account for:

- Output voltage swing
- External protection diode ratings
- Supply transients
- Temperature-dependent behaviour
- Input DC offset
- Required distortion performance
- Additional engineering margin

Final supply voltage selection
remains pending.
![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system%2C%20%26quot%3Bsystem-ui%26quot%3B%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20sans-serif%22%20font-weight%3D%22430%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb\(26%2C%2028%2C%2031\)%22%20viewBox%3D%220%200%20360%20245%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Ctext%20x%3D%2212%22%20y%3D%2223%22%20font-size%3D%2212%22%20font-weight%3D%22bold%22%20fill%3D%22currentColor%22%3ENominal%20supply%20%C2%B112%20V%3C%2Ftext%3E%3Crect%20x%3D%2230%22%20y%3D%2236%22%20width%3D%22300%22%20height%3D%2224%22%20rx%3D%223%22%20fill%3D%22currentColor%22%20opacity%3D%22.07%22%2F%3E%3Crect%20x%3D%2261.25%22%20y%3D%2236%22%20width%3D%22225%22%20height%3D%2224%22%20fill%3D%22%23648de5%22%20opacity%3D%22.28%22%2F%3E%3Crect%20x%3D%22286.25%22%20y%3D%2236%22%20width%3D%2243.75%22%20height%3D%2224%22%20fill%3D%22%23dc6565%22%20opacity%3D%22.12%22%2F%3E%3Cline%20x1%3D%2271.17550000000001%22%20x2%3D%22288.8245%22%20y1%3D%2248%22%20y2%3D%2248%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%223%22%2F%3E%3Cline%20x1%3D%22286.25%22%20x2%3D%22288.8245%22%20y1%3D%2248%22%20y2%3D%2248%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%224%22%2F%3E%3Ccircle%20cx%3D%2271.17550000000001%22%20cy%3D%2248%22%20r%3D%224%22%20fill%3D%22%23E99138%22%2F%3E%3Ccircle%20cx%3D%22288.8245%22%20cy%3D%2248%22%20r%3D%224%22%20fill%3D%22%23dc6565%22%2F%3E%3Cline%20x1%3D%2261.25%22%20x2%3D%2261.25%22%20y1%3D%2231%22%20y2%3D%2265%22%20stroke%3D%22currentColor%22%20stroke-dasharray%3D%223%202%22%20opacity%3D%22.5%22%2F%3E%3Ctext%20x%3D%2261.25%22%20y%3D%2279%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20font-size%3D%2210%22%3E-9.5%20V%3C%2Ftext%3E%3Cline%20x1%3D%22180%22%20x2%3D%22180%22%20y1%3D%2231%22%20y2%3D%2265%22%20stroke%3D%22currentColor%22%20stroke-dasharray%3D%223%202%22%20opacity%3D%22.5%22%2F%3E%3Ctext%20x%3D%22180%22%20y%3D%2279%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20font-size%3D%2210%22%3E0%20V%3C%2Ftext%3E%3Cline%20x1%3D%22286.25%22%20x2%3D%22286.25%22%20y1%3D%2231%22%20y2%3D%2265%22%20stroke%3D%22currentColor%22%20stroke-dasharray%3D%223%202%22%20opacity%3D%22.5%22%2F%3E%3Ctext%20x%3D%22286.25%22%20y%3D%2279%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20font-size%3D%2210%22%3E%2B8.5%20V%3C%2Ftext%3E%3Ctext%20x%3D%22348%22%20y%3D%2294%22%20text-anchor%3D%22end%22%20fill%3D%22%23dc6565%22%20font-size%3D%2211%22%3EPositive%20margin%3A%20-0.20596%20V%3C%2Ftext%3E%3Ctext%20x%3D%2212%22%20y%3D%22125%22%20font-size%3D%2212%22%20font-weight%3D%22bold%22%20fill%3D%22currentColor%22%3EWorst-case%20supply%20%C2%B111.4%20V%3C%2Ftext%3E%3Crect%20x%3D%2237.5%22%20y%3D%22138%22%20width%3D%22285%22%20height%3D%2224%22%20rx%3D%223%22%20fill%3D%22currentColor%22%20opacity%3D%22.07%22%2F%3E%3Crect%20x%3D%2268.75%22%20y%3D%22138%22%20width%3D%22210%22%20height%3D%2224%22%20fill%3D%22%23648de5%22%20opacity%3D%22.28%22%2F%3E%3Crect%20x%3D%22278.75%22%20y%3D%22138%22%20width%3D%2243.75%22%20height%3D%2224%22%20fill%3D%22%23dc6565%22%20opacity%3D%22.12%22%2F%3E%3Cline%20x1%3D%2271.17550000000001%22%20x2%3D%22288.8245%22%20y1%3D%22150%22%20y2%3D%22150%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%223%22%2F%3E%3Cline%20x1%3D%22278.75%22%20x2%3D%22288.8245%22%20y1%3D%22150%22%20y2%3D%22150%22%20stroke%3D%22%23dc6565%22%20stroke-width%3D%224%22%2F%3E%3Ccircle%20cx%3D%2271.17550000000001%22%20cy%3D%22150%22%20r%3D%224%22%20fill%3D%22%23E99138%22%2F%3E%3Ccircle%20cx%3D%22288.8245%22%20cy%3D%22150%22%20r%3D%224%22%20fill%3D%22%23dc6565%22%2F%3E%3Cline%20x1%3D%2268.75%22%20x2%3D%2268.75%22%20y1%3D%22133%22%20y2%3D%22167%22%20stroke%3D%22currentColor%22%20stroke-dasharray%3D%223%202%22%20opacity%3D%22.5%22%2F%3E%3Ctext%20x%3D%2268.75%22%20y%3D%22181%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20font-size%3D%2210%22%3E-8.9%20V%3C%2Ftext%3E%3Cline%20x1%3D%22180%22%20x2%3D%22180%22%20y1%3D%22133%22%20y2%3D%22167%22%20stroke%3D%22currentColor%22%20stroke-dasharray%3D%223%202%22%20opacity%3D%22.5%22%2F%3E%3Ctext%20x%3D%22180%22%20y%3D%22181%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20font-size%3D%2210%22%3E0%20V%3C%2Ftext%3E%3Cline%20x1%3D%22278.75%22%20x2%3D%22278.75%22%20y1%3D%22133%22%20y2%3D%22167%22%20stroke%3D%22currentColor%22%20stroke-dasharray%3D%223%202%22%20opacity%3D%22.5%22%2F%3E%3Ctext%20x%3D%22278.75%22%20y%3D%22181%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20font-size%3D%2210%22%3E%2B7.9%20V%3C%2Ftext%3E%3Ctext%20x%3D%22348%22%20y%3D%22196%22%20text-anchor%3D%22end%22%20fill%3D%22%23dc6565%22%20font-size%3D%2211%22%3EPositive%20margin%3A%20-0.80596%20V%3C%2Ftext%3E%3Crect%20x%3D%2215%22%20y%3D%22221%22%20width%3D%2210%22%20height%3D%2210%22%20fill%3D%22%23648de5%22%20opacity%3D%22.5%22%2F%3E%3Ctext%20x%3D%2231%22%20y%3D%22230%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3ECM%20range%3C%2Ftext%3E%3Crect%20x%3D%22114%22%20y%3D%22221%22%20width%3D%2210%22%20height%3D%2210%22%20fill%3D%22%23E99138%22%2F%3E%3Ctext%20x%3D%22130%22%20y%3D%22230%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3EInput%20signal%3C%2Ftext%3E%3Crect%20x%3D%22230%22%20y%3D%22221%22%20width%3D%2210%22%20height%3D%2210%22%20fill%3D%22%23dc6565%22%2F%3E%3Ctext%20x%3D%22246%22%20y%3D%22230%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3EOutside%20range%3C%2Ftext%3E%3C%2Fsvg%3E)
![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system%2C%20%26quot%3Bsystem-ui%26quot%3B%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20sans-serif%22%20font-weight%3D%22430%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb\(26%2C%2028%2C%2031\)%22%20viewBox%3D%220%200%20340%20105%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Crect%20x%3D%2215%22%20y%3D%2231%22%20width%3D%22310%22%20height%3D%2223%22%20rx%3D%223%22%20fill%3D%22currentColor%22%20opacity%3D%22.07%22%2F%3E%3Crect%20x%3D%22142.3327719298245%22%20y%3D%2231%22%20width%3D%2285.89474129768868%22%20height%3D%2223%22%20fill%3D%22%2345a078%22%20opacity%3D%22.25%22%2F%3E%3Cline%20x1%3D%22142.3327719298245%22%20x2%3D%22142.3327719298245%22%20y1%3D%2222%22%20y2%3D%2260%22%20stroke%3D%22currentColor%22%20stroke-dasharray%3D%223%203%22%2F%3E%3Cline%20x1%3D%22228.2275132275132%22%20x2%3D%22228.2275132275132%22%20y1%3D%2222%22%20y2%3D%2260%22%20stroke%3D%22currentColor%22%20stroke-dasharray%3D%223%203%22%2F%3E%3Cline%20x1%3D%2283.88888888888889%22%20x2%3D%2283.88888888888889%22%20y1%3D%2213%22%20y2%3D%2264%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.5%22%2F%3E%3Ccircle%20cx%3D%2283.88888888888889%22%20cy%3D%2242.5%22%20r%3D%225%22%20fill%3D%22%23E99138%22%2F%3E%3Ctext%20x%3D%2283.88888888888889%22%20y%3D%2210%22%20text-anchor%3D%22middle%22%20font-size%3D%2211%22%20fill%3D%22%23E99138%22%3E12.00%20V%3C%2Ftext%3E%3Ctext%20x%3D%2215%22%20y%3D%2276%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3E11%20V%3C%2Ftext%3E%3Ctext%20x%3D%22325%22%20y%3D%2276%22%20text-anchor%3D%22end%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3E15.5%20V%3C%2Ftext%3E%3Ctext%20x%3D%22190%22%20y%3D%2295%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3EModeled%20overlap%3A%2012.848%E2%80%9314.095%20V%3C%2Ftext%3E%3C%2Fsvg%3E)

$$
\boxed{V_{CM,LOW,NOM}=-9.5\ \mathrm V}
$$

$$
\boxed{V_{CM,HIGH,NOM}=8.5\ \mathrm V}
$$

$$
\boxed{V_{CM,WINDOW}=18\ \mathrm V}
$$

$$
\boxed{V_{CM,CENTER}=-0.5\ \mathrm V}
$$

$$
\boxed{M_{CM,+}=-0.20596\ \mathrm V}
$$

$$
\boxed{M_{CM,-}=0.79404\ \mathrm V}
$$

$$
\boxed{V_{CM,LOW,WC}=-8.9\ \mathrm V}
$$

$$
\boxed{V_{CM,HIGH,WC}=7.9\ \mathrm V}
$$

$$
\boxed{M_{CM,+,WC}=-0.80596\ \mathrm V}
$$

$$
\boxed{M_{CM,-,WC}=0.19404\ \mathrm V}
$$

$$
\boxed{V_{RMS,CM,NOM}\approx6.01040764\ \mathrm V}
$$

$$
\boxed{L_{CM,NOM}\approx17.79204451\ \mathrm{dBu}}
$$

$$
\boxed{V_{RMS,CM,WC}\approx5.58614357\ \mathrm V}
$$

$$
\boxed{L_{CM,WC}\approx17.15620782\ \mathrm{dBu}}
$$

$$
\boxed{V_{CC,REQ}=12.20596\ \mathrm V}
$$

$$
\boxed{|V_{EE,REQ}|=11.20596\ \mathrm V}
$$

$$
\boxed{V_{RAIL,REQ}=12.20596\ \mathrm V}
$$

$$
\boxed{V_{RAIL,NOM,REQ}\approx12.84837895\ \mathrm V}
$$

#### 4.3.8 Engineering Evaluation

The preliminary common-mode analysis
indicates that the nominal ±12 V supply
does not satisfy the intended +18 dBu
sinusoidal input requirement.

| Parameter | Nominal | Worst-case |
|---|---:|---:|
| Lower CM limit | -9.5 V | -8.9 V |
| Upper CM limit | +8.5 V | +7.9 V |
| CM window | 18 V | 16.8 V |
| CM center | -0.5 V | -0.5 V |
| Positive margin | -205.96 mV | -805.96 mV |
| Negative margin | +794.04 mV | +194.04 mV |
| Input level boundary | +17.792 dBu | +17.156 dBu |

The positive common-mode boundary
is the limiting condition.

The calculated minimum nominal
symmetrical supply voltage, including
the assumed ±5% supply tolerance,
is approximately ±12.84838 V.

This value represents a theoretical
minimum without additional headroom.

The following engineering alternatives
remain open:

- Increased analog supply voltage
- Reduced input amplitude before buffering
- Alternative operational amplifier
- Revised maximum input level specification

The existing gain control potentiometer
is located after the voltage follower.

Therefore, potentiometer attenuation
cannot resolve input common-mode
limitations of the voltage follower.

Further verification is required:

- Common-mode range at actual supply voltage
- Output voltage swing
- Input DC offset
- Temperature-dependent behaviour
- External protection diode compatibility
- Supply rail transients
- Required distortion performance
- Additional engineering headroom

Preliminary mathematical analysis completed.

The current supply configuration does
not satisfy the evaluated model.

Final hardware decision remains pending.
### 4.4 Output Voltage Swing

The operational amplifier output stage
requires voltage headroom relative to
the positive and negative supply rails.

The available output voltage swing
depends on the output load.

#### 4.4.1 Datasheet Output Characteristics
![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system%2C%20%26quot%3Bsystem-ui%26quot%3B%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20sans-serif%22%20font-weight%3D%22430%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb\(26%2C%2028%2C%2031\)%22%20viewBox%3D%220%200%20350%20245%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Crect%20x%3D%2248%22%20y%3D%2223%22%20width%3D%22278%22%20height%3D%22185%22%20fill%3D%22currentColor%22%20opacity%3D%22.025%22%2F%3E%3Crect%20x%3D%2248%22%20y%3D%2223%22%20width%3D%22278%22%20height%3D%2222%22%20fill%3D%22%23dc6565%22%20opacity%3D%22.13%22%2F%3E%3Crect%20x%3D%2248%22%20y%3D%22195%22%20width%3D%22278%22%20height%3D%2213%22%20fill%3D%22%23dc6565%22%20opacity%3D%22.13%22%2F%3E%3Cline%20x1%3D%2248%22%20x2%3D%22326%22%20y1%3D%2223%22%20y2%3D%2223%22%20stroke%3D%22currentColor%22%20stroke-dasharray%3D%224%203%22%20opacity%3D%22.5%22%2F%3E%3Ctext%20x%3D%2240%22%20y%3D%2226%22%20text-anchor%3D%22end%22%20fill%3D%22currentColor%22%20font-size%3D%2210%22%3E%2BVCC%3C%2Ftext%3E%3Cline%20x1%3D%2248%22%20x2%3D%22326%22%20y1%3D%2245%22%20y2%3D%2245%22%20stroke%3D%22currentColor%22%20stroke-dasharray%3D%224%203%22%20opacity%3D%22.5%22%2F%3E%3Ctext%20x%3D%2240%22%20y%3D%2248%22%20text-anchor%3D%22end%22%20fill%3D%22currentColor%22%20font-size%3D%2210%22%3EVHIGH%3C%2Ftext%3E%3Cline%20x1%3D%2248%22%20x2%3D%22326%22%20y1%3D%22115%22%20y2%3D%22115%22%20stroke%3D%22currentColor%22%20stroke-dasharray%3D%224%203%22%20opacity%3D%22.5%22%2F%3E%3Ctext%20x%3D%2240%22%20y%3D%22118%22%20text-anchor%3D%22end%22%20fill%3D%22currentColor%22%20font-size%3D%2210%22%3E0%20V%3C%2Ftext%3E%3Cline%20x1%3D%2248%22%20x2%3D%22326%22%20y1%3D%22195%22%20y2%3D%22195%22%20stroke%3D%22currentColor%22%20stroke-dasharray%3D%224%203%22%20opacity%3D%22.5%22%2F%3E%3Ctext%20x%3D%2240%22%20y%3D%22198%22%20text-anchor%3D%22end%22%20fill%3D%22currentColor%22%20font-size%3D%2210%22%3EVLOW%3C%2Ftext%3E%3Cline%20x1%3D%2248%22%20x2%3D%22326%22%20y1%3D%22208%22%20y2%3D%22208%22%20stroke%3D%22currentColor%22%20stroke-dasharray%3D%224%203%22%20opacity%3D%22.5%22%2F%3E%3Ctext%20x%3D%2240%22%20y%3D%22211%22%20text-anchor%3D%22end%22%20fill%3D%22currentColor%22%20font-size%3D%2210%22%3EVEE%3C%2Ftext%3E%3Cpath%20d%3D%22M48%20115%20L49.269406392694066%20109.66652394862902%20L50.53881278538813%20104.35060378047888%20L51.80821917808219%2099.06973759112259%20L53.077625570776256%2093.84130809105368%20L54.34703196347032%2088.68252538806065%20L55.61643835616438%2083.61037033774747%20L56.885844748858446%2078.64153864866958%20L58.15525114155251%2073.79238592607152%20L59.42465753424658%2069.07887383512212%20L60.694063926940636%2064.5165175608586%20L61.9634703196347%2060.12033473778262%20L63.23287671232877%2055.9047960172135%20L64.50228310502283%2051.88377743511322%20L65.77168949771689%2048.07051473717112%20L67.04109589041096%2044.47755981149369%20L68.31050228310502%2041.11673937230732%20L69.57990867579909%2037.99911603067247%20L70.84931506849315%2035.13495188035033%20L72.11872146118722%2032.533674718684324%20L73.38812785388127%2030.203847013685063%20L74.65753424657534%2028.153137719467964%20L75.9269406392694%2026.388297032816965%20L77.19634703196347%2024.91513417396662%20L78.46575342465754%2023.73849826474033%20L79.7351598173516%2022.862262366986855%20L81.00456621004565%2022.289310733854933%20L82.27397260273972%2022.021529315870154%20L83.54337899543378%2022.059799553064806%20L84.81278538812785%2022.40399547359455%20L86.08219178082192%2023.052984108392337%20L87.35159817351598%2024.00462922049482%20L88.62100456621005%2025.255798336765366%20L89.89041095890411%2026.802373058868042%20L91.15981735159818%2028.639262619552355%20L92.42922374429224%2030.76042063962653%20L93.6986301369863%2033.15886503046117%20L94.96803652968036%2035.8267009765117%20L96.23744292237443%2038.75514692220905%20L97.5068493150685%2041.93456347767953%20L98.77625570776254%2045.35448514814634%20L100.04566210045661%2049.00365478257075%20L101.31506849315068%2052.87006062814135%20L102.58447488584474%2056.940975868640145%20L103.85388127853881%2061.20300051653999%20L105.12328767123287%2065.64210552094016%20L106.39269406392694%2070.24367894615153%20L107.662100456621%2074.99257406892883%20L108.93150684931507%2079.87315923603126%20L110.20091324200914%2084.86936931799765%20L111.4703196347032%2089.96475858976976%20L112.73972602739725%2095.14255486409897%20L114.00913242009132%20100.38571469954888%20L115.27853881278538%20105.6769795013696%20L116.54794520547945%20110.99893233057865%20L117.81735159817352%20116.3340552342544%20L119.08675799086758%20121.66478690833105%20L120.35616438356163%20126.97358050309%20L121.6255707762557%20132.2429613810723%20L122.89497716894977%20137.45558463729503%20L124.16438356164383%20142.59429219243458%20L125.4337899543379%20147.64216927104698%20L126.70319634703196%20152.5826000789201%20L127.97260273972603%20157.39932249628666%20L129.2420091324201%20162.0764816068683%20L130.51141552511416%20166.59868188655295%20L131.78082191780823%20170.95103787991778%20L133.0502283105023%20175.11922319779006%20L134.31963470319636%20179.08951767456333%20L135.58904109589042%20182.84885253004333%20L136.8584474885845%20186.38485338716802%20L138.12785388127855%20189.68588100400248%20L139.3972602739726%20192.7410695859332%20L140.66666666666666%20195.54036255195277%20L141.93607305936072%20198.0745456373042%20L143.2054794520548%20200.33527722352358%20L144.47488584474885%20202.31511579604546%20L145.74429223744292%20204.00754443898967%20L147.013698630137%20205.40699228650269%20L148.28310502283105%20206.50885286004262%20L149.5525114155251%20207.3094992312482%20L150.82191780821915%20207.80629596048146%20L152.09132420091322%20207.99760777174623%20L153.3607305936073%20207.88280493542806%20L154.63013698630135%20207.46226534113754%20L155.89954337899542%20206.73737325383354%20L157.16894977168948%20205.7105147573214%20L158.43835616438355%20204.385069900124%20L159.70776255707761%20202.76540156957867%20L160.97716894977168%20200.8568411307827%20L162.24657534246575%20198.66567087765867%20L163.5159817351598%20196.19910335390412%20L164.78538812785388%20193.46525761189437%20L166.05479452054794%20190.47313248768458%20L167.324200913242%20187.23257698008098%20L168.59360730593608%20183.75425783128205%20L169.86301369863014%20180.04962441580318%20L171.1324200913242%20176.13087105325738%20L172.40182648401827%20172.01089686904444%20L173.67123287671234%20167.70326333507396%20L174.9406392694064%20163.22214963028145%20L176.21004566210044%20158.5823059678754%20L177.4794520547945%20153.79900504294548%20L178.74885844748857%20148.88799176024787%20L180.01826484018264%20143.8654314076466%20L181.2876712328767%20138.7478564458054%20L182.55707762557077%20133.55211208927835%20L183.82648401826484%20128.29530085812723%20L185.0958904109589%20122.99472628258255%20L186.36529680365297%20117.66783594605059%20L187.63470319634703%20112.33216405394954%20L188.9041095890411%20107.00527371741751%20L190.17351598173516%20101.70469914187288%20L191.44292237442923%2096.44788791072168%20L192.71232876712327%2091.25214355419463%20L193.98173515981736%2086.13456859235343%20L195.2511415525114%2081.11200823975224%20L196.5205479452055%2076.20099495705456%20L197.78995433789953%2071.41769403212469%20L199.05936073059362%2066.77785036971858%20L200.32876712328766%2062.296736664926094%20L201.59817351598176%2057.989103130955584%20L202.8675799086758%2053.869128946742705%20L204.13698630136986%2049.95037558419685%20L205.40639269406392%2046.24574216871805%20L206.675799086758%2042.767423019919036%20L207.94520547945206%2039.52686751231545%20L209.21461187214612%2036.534742388105656%20L210.4840182648402%2033.800896646095936%20L211.75342465753425%2031.334329122341344%20L213.0228310502283%2029.143158869217345%20L214.29223744292239%2027.234598430421343%20L215.56164383561642%2025.614930099876034%20L216.83105022831052%2024.289485242678623%20L218.10045662100455%2023.26262674616649%20L219.36986301369865%2022.537734658862462%20L220.63926940639269%2022.117195064571945%20L221.90867579908675%2022.00239222825377%20L223.17808219178082%2022.193704039518522%20L224.44748858447488%2022.690500768751775%20L225.71689497716895%2023.49114713995735%20L226.986301369863%2024.5930077134973%20L228.25570776255708%2025.99245556101033%20L229.52511415525115%2027.684884203954496%20L230.79452054794518%2029.664722776476324%20L232.06392694063928%2031.92545436269579%20L233.33333333333331%2034.45963744804716%20L234.6027397260274%2037.25893041406678%20L235.87214611872145%2040.314118995997475%20L237.14155251141554%2043.61514661283189%20L238.41095890410958%2047.151147469956555%20L239.68036529680367%2050.91048232543662%20L240.9497716894977%2054.88077680220983%20L242.21917808219177%2059.04896212008222%20L243.48858447488584%2063.401318113446976%20L244.7579908675799%2067.92351839313159%20L246.02739726027397%2072.6006775037132%20L247.29680365296804%2077.4173999210798%20L248.5662100456621%2082.3578307289529%20L249.83561643835617%2087.40570780756542%20L251.1050228310502%2092.54441536270487%20L252.3744292237443%2097.75703861892774%20L253.64383561643834%20103.02641949690982%20L254.91324200913243%20108.33521309166886%20L256.18264840182644%20113.66594476574548%20L257.45205479452056%20119.00106766942135%20L258.7214611872146%20124.32302049863031%20L259.9908675799087%20129.61428530045114%20L261.2602739726027%20134.8574451359009%20L262.5296803652968%20140.03524141023016%20L263.79908675799084%20145.13063068200222%20L265.06849315068496%20150.12684076396874%20L266.33789954337897%20155.00742593107108%20L267.6073059360731%20159.7563210538485%20L268.8767123287671%20164.35789447905967%20L270.1461187214612%20168.79699948345996%20L271.41552511415523%20173.05902413135976%20L272.68493150684935%20177.1299393718586%20L273.95433789954336%20180.9963452174292%20L275.2237442922375%20184.6455148518537%20L276.4931506849315%20188.06543652232034%20L277.7625570776256%20191.2448530777909%20L279.0319634703196%20194.17329902348825%20L280.3013698630137%20196.8411349695388%20L281.57077625570776%20199.23957936037343%20L282.8401826484018%20201.36073738044763%20L284.1095890410959%20203.19762694113194%20L285.37899543378995%20204.7442016632346%20L286.648401826484%20205.99537077950515%20L287.9178082191781%20206.94701589160763%20L289.18721461187215%20207.59600452640547%20L290.4566210045662%20207.9402004469352%20L291.7260273972603%20207.97847068412983%20L292.99543378995435%20207.7106892661451%20L294.2648401826484%20207.13773763301316%20L295.5342465753425%20206.26150173525969%20L296.80365296803654%20205.08486582603342%20L298.07305936073055%20203.61170296718302%20L299.3424657534247%20201.84686228053204%20L300.6118721461187%20199.79615298631498%20L301.8812785388128%20197.46632528131573%20L303.1506849315068%20194.8650481196497%20L304.4200913242009%20192.00088396932756%20L305.689497716895%20188.88326062769266%20L306.958904109589%20185.52244018850632%20L308.2283105022831%20181.92948526282893%20L309.49771689497715%20178.1162225648869%20L310.7671232876712%20174.09520398278653%20L312.0365296803653%20169.87966526221746%20L313.30593607305934%20165.48348243914137%20L314.5753424657534%20160.92112616487793%20L315.8447488584475%20156.20761407392857%20L317.11415525114154%20151.35846135133056%20L318.3835616438356%20146.38962966225256%20L319.65296803652967%20141.31747461193945%20L320.92237442922374%20136.1586919089463%20L322.1917808219178%20130.93026240887747%20L323.46118721461187%20125.64939621952122%20L324.73059360730593%20120.33347605137114%20L326%20115.00000000000004%22%20fill%3D%22none%22%20stroke%3D%22currentColor%22%20stroke-dasharray%3D%224%203%22%20opacity%3D%22.4%22%2F%3E%3Cpath%20d%3D%22M48%20115%20L49.269406392694066%20109.66652394862902%20L50.53881278538813%20104.35060378047888%20L51.80821917808219%2099.06973759112259%20L53.077625570776256%2093.84130809105368%20L54.34703196347032%2088.68252538806065%20L55.61643835616438%2083.61037033774747%20L56.885844748858446%2078.64153864866958%20L58.15525114155251%2073.79238592607152%20L59.42465753424658%2069.07887383512212%20L60.694063926940636%2064.5165175608586%20L61.9634703196347%2060.12033473778262%20L63.23287671232877%2055.9047960172135%20L64.50228310502283%2051.88377743511322%20L65.77168949771689%2048.07051473717112%20L67.04109589041096%2045%20L68.31050228310502%2045%20L69.57990867579909%2045%20L70.84931506849315%2045%20L72.11872146118722%2045%20L73.38812785388127%2045%20L74.65753424657534%2045%20L75.9269406392694%2045%20L77.19634703196347%2045%20L78.46575342465754%2045%20L79.7351598173516%2045%20L81.00456621004565%2045%20L82.27397260273972%2045%20L83.54337899543378%2045%20L84.81278538812785%2045%20L86.08219178082192%2045%20L87.35159817351598%2045%20L88.62100456621005%2045%20L89.89041095890411%2045%20L91.15981735159818%2045%20L92.42922374429224%2045%20L93.6986301369863%2045%20L94.96803652968036%2045%20L96.23744292237443%2045%20L97.5068493150685%2045%20L98.77625570776254%2045.35448514814634%20L100.04566210045661%2049.00365478257075%20L101.31506849315068%2052.87006062814135%20L102.58447488584474%2056.940975868640145%20L103.85388127853881%2061.20300051653999%20L105.12328767123287%2065.64210552094016%20L106.39269406392694%2070.24367894615153%20L107.662100456621%2074.99257406892883%20L108.93150684931507%2079.87315923603126%20L110.20091324200914%2084.86936931799765%20L111.4703196347032%2089.96475858976976%20L112.73972602739725%2095.14255486409897%20L114.00913242009132%20100.38571469954888%20L115.27853881278538%20105.6769795013696%20L116.54794520547945%20110.99893233057865%20L117.81735159817352%20116.3340552342544%20L119.08675799086758%20121.66478690833105%20L120.35616438356163%20126.97358050309%20L121.6255707762557%20132.2429613810723%20L122.89497716894977%20137.45558463729503%20L124.16438356164383%20142.59429219243458%20L125.4337899543379%20147.64216927104698%20L126.70319634703196%20152.5826000789201%20L127.97260273972603%20157.39932249628666%20L129.2420091324201%20162.0764816068683%20L130.51141552511416%20166.59868188655295%20L131.78082191780823%20170.95103787991778%20L133.0502283105023%20175.11922319779006%20L134.31963470319636%20179.08951767456333%20L135.58904109589042%20182.84885253004333%20L136.8584474885845%20186.38485338716802%20L138.12785388127855%20189.68588100400248%20L139.3972602739726%20192.7410695859332%20L140.66666666666666%20195%20L141.93607305936072%20195%20L143.2054794520548%20195%20L144.47488584474885%20195%20L145.74429223744292%20195%20L147.013698630137%20195%20L148.28310502283105%20195%20L149.5525114155251%20195%20L150.82191780821915%20195%20L152.09132420091322%20195%20L153.3607305936073%20195%20L154.63013698630135%20195%20L155.89954337899542%20195%20L157.16894977168948%20195%20L158.43835616438355%20195%20L159.70776255707761%20195%20L160.97716894977168%20195%20L162.24657534246575%20195%20L163.5159817351598%20195%20L164.78538812785388%20193.46525761189437%20L166.05479452054794%20190.47313248768458%20L167.324200913242%20187.23257698008098%20L168.59360730593608%20183.75425783128205%20L169.86301369863014%20180.04962441580318%20L171.1324200913242%20176.13087105325738%20L172.40182648401827%20172.01089686904444%20L173.67123287671234%20167.70326333507396%20L174.9406392694064%20163.22214963028145%20L176.21004566210044%20158.5823059678754%20L177.4794520547945%20153.79900504294548%20L178.74885844748857%20148.88799176024787%20L180.01826484018264%20143.8654314076466%20L181.2876712328767%20138.7478564458054%20L182.55707762557077%20133.55211208927835%20L183.82648401826484%20128.29530085812723%20L185.0958904109589%20122.99472628258255%20L186.36529680365297%20117.66783594605059%20L187.63470319634703%20112.33216405394954%20L188.9041095890411%20107.00527371741751%20L190.17351598173516%20101.70469914187288%20L191.44292237442923%2096.44788791072168%20L192.71232876712327%2091.25214355419463%20L193.98173515981736%2086.13456859235343%20L195.2511415525114%2081.11200823975224%20L196.5205479452055%2076.20099495705456%20L197.78995433789953%2071.41769403212469%20L199.05936073059362%2066.77785036971858%20L200.32876712328766%2062.296736664926094%20L201.59817351598176%2057.989103130955584%20L202.8675799086758%2053.869128946742705%20L204.13698630136986%2049.95037558419685%20L205.40639269406392%2046.24574216871805%20L206.675799086758%2045%20L207.94520547945206%2045%20L209.21461187214612%2045%20L210.4840182648402%2045%20L211.75342465753425%2045%20L213.0228310502283%2045%20L214.29223744292239%2045%20L215.56164383561642%2045%20L216.83105022831052%2045%20L218.10045662100455%2045%20L219.36986301369865%2045%20L220.63926940639269%2045%20L221.90867579908675%2045%20L223.17808219178082%2045%20L224.44748858447488%2045%20L225.71689497716895%2045%20L226.986301369863%2045%20L228.25570776255708%2045%20L229.52511415525115%2045%20L230.79452054794518%2045%20L232.06392694063928%2045%20L233.33333333333331%2045%20L234.6027397260274%2045%20L235.87214611872145%2045%20L237.14155251141554%2045%20L238.41095890410958%2047.151147469956555%20L239.68036529680367%2050.91048232543662%20L240.9497716894977%2054.88077680220983%20L242.21917808219177%2059.04896212008222%20L243.48858447488584%2063.401318113446976%20L244.7579908675799%2067.92351839313159%20L246.02739726027397%2072.6006775037132%20L247.29680365296804%2077.4173999210798%20L248.5662100456621%2082.3578307289529%20L249.83561643835617%2087.40570780756542%20L251.1050228310502%2092.54441536270487%20L252.3744292237443%2097.75703861892774%20L253.64383561643834%20103.02641949690982%20L254.91324200913243%20108.33521309166886%20L256.18264840182644%20113.66594476574548%20L257.45205479452056%20119.00106766942135%20L258.7214611872146%20124.32302049863031%20L259.9908675799087%20129.61428530045114%20L261.2602739726027%20134.8574451359009%20L262.5296803652968%20140.03524141023016%20L263.79908675799084%20145.13063068200222%20L265.06849315068496%20150.12684076396874%20L266.33789954337897%20155.00742593107108%20L267.6073059360731%20159.7563210538485%20L268.8767123287671%20164.35789447905967%20L270.1461187214612%20168.79699948345996%20L271.41552511415523%20173.05902413135976%20L272.68493150684935%20177.1299393718586%20L273.95433789954336%20180.9963452174292%20L275.2237442922375%20184.6455148518537%20L276.4931506849315%20188.06543652232034%20L277.7625570776256%20191.2448530777909%20L279.0319634703196%20194.17329902348825%20L280.3013698630137%20195%20L281.57077625570776%20195%20L282.8401826484018%20195%20L284.1095890410959%20195%20L285.37899543378995%20195%20L286.648401826484%20195%20L287.9178082191781%20195%20L289.18721461187215%20195%20L290.4566210045662%20195%20L291.7260273972603%20195%20L292.99543378995435%20195%20L294.2648401826484%20195%20L295.5342465753425%20195%20L296.80365296803654%20195%20L298.07305936073055%20195%20L299.3424657534247%20195%20L300.6118721461187%20195%20L301.8812785388128%20195%20L303.1506849315068%20194.8650481196497%20L304.4200913242009%20192.00088396932756%20L305.689497716895%20188.88326062769266%20L306.958904109589%20185.52244018850632%20L308.2283105022831%20181.92948526282893%20L309.49771689497715%20178.1162225648869%20L310.7671232876712%20174.09520398278653%20L312.0365296803653%20169.87966526221746%20L313.30593607305934%20165.48348243914137%20L314.5753424657534%20160.92112616487793%20L315.8447488584475%20156.20761407392857%20L317.11415525114154%20151.35846135133056%20L318.3835616438356%20146.38962966225256%20L319.65296803652967%20141.31747461193945%20L320.92237442922374%20136.1586919089463%20L322.1917808219178%20130.93026240887747%20L323.46118721461187%20125.64939621952122%20L324.73059360730593%20120.33347605137114%20L326%20115.00000000000004%22%20fill%3D%22none%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.5%22%2F%3E%3Ctext%20x%3D%22187%22%20y%3D%2215%22%20text-anchor%3D%22middle%22%20fill%3D%22%23dc6565%22%20font-size%3D%2210%22%3EPositive%20output%20headroom%3C%2Ftext%3E%3Ctext%20x%3D%22187%22%20y%3D%22225%22%20text-anchor%3D%22middle%22%20fill%3D%22%23dc6565%22%20font-size%3D%2210%22%3ENegative%20output%20headroom%3C%2Ftext%3E%3Ctext%20x%3D%22187%22%20y%3D%22241%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20font-size%3D%2210%22%3ETime%20%E2%86%92%3C%2Ftext%3E%3C%2Fsvg%3E)
Reference:
Texas Instruments SBOS058B,
Section 5.7, page 8.

| Parameter | RL = 10 kΩ | RL = 2 kΩ |
|---|---:|---:|
| Positive output limit | VCC - 1.2 V | VCC - 1.5 V |
| Negative output limit | VEE + 0.5 V | VEE + 1.2 V |

| Additional parameter | Typical |
|---|---:|
| Short-circuit sourcing current | +36 mA |
| Short-circuit sinking current | -30 mA |
| Closed-loop output impedance at 10 kHz | 0.01 Ω |
| Open-loop output impedance at 10 kHz | 10 Ω |

Short-circuit current does not represent
the available linear output current.

The datasheet reference conditions
include ±15 V supply and 25 °C.

The rail-relative output limits are
applied to the ±12 V configuration
as a preliminary engineering model.

#### 4.4.2 Effective Output Load
![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system%2C%20%26quot%3Bsystem-ui%26quot%3B%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20sans-serif%22%20font-weight%3D%22430%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb\(26%2C%2028%2C%2031\)%22%20viewBox%3D%220%200%20350%20235%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Cg%20fill%3D%22none%22%20stroke%3D%22currentColor%22%20stroke-width%3D%221.6%22%20stroke-linejoin%3D%22round%22%3E%3Cpath%20d%3D%22M10%2055%20H55%20M55%2030%20V110%20L135%2070%20Z%20M135%2070%20H176%20M176%2070%20H185%20M235%2070%20H278%20V120%22%2F%3E%3Cpath%20d%3D%22M156%2070%20V107%20H35%20V85%20H55%22%20stroke%3D%22%23648de5%22%2F%3E%3Crect%20x%3D%22185%22%20y%3D%2262%22%20width%3D%2250%22%20height%3D%2216%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222%22%2F%3E%3Crect%20x%3D%22271%22%20y%3D%22120%22%20width%3D%2214%22%20height%3D%2255%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222%22%2F%3E%3Cpath%20d%3D%22M278%20175%20V201%20M265%20201%20H291%20M270%20207%20H286%20M275%20213%20H281%22%2F%3E%3Cpath%20d%3D%22M335%20147%20H287%20M295%20142%20L287%20147%20L295%20152%22%2F%3E%3Cpath%20d%3D%22M165%2047%20H248%20M241%2042%20L248%2047%20L241%2052%22%20stroke%3D%22%2345a078%22%20stroke-width%3D%222%22%2F%3E%3Ccircle%20cx%3D%22156%22%20cy%3D%2270%22%20r%3D%223%22%20fill%3D%22currentColor%22%2F%3E%3C%2Fg%3E%3Cg%20fill%3D%22currentColor%22%20font-size%3D%2211%22%3E%3Ctext%20x%3D%2262%22%20y%3D%2260%22%20font-size%3D%2216%22%3E%2B%3C%2Ftext%3E%3Ctext%20x%3D%2262%22%20y%3D%2290%22%20font-size%3D%2216%22%3E%E2%88%92%3C%2Ftext%3E%3Ctext%20x%3D%2289%22%20y%3D%2275%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%3EOPA2134%3C%2Ftext%3E%3Ctext%20x%3D%2290%22%20y%3D%2223%22%20text-anchor%3D%22middle%22%20fill%3D%22%23E99138%22%3EU1A%3C%2Ftext%3E%3Ctext%20x%3D%22156%22%20y%3D%2229%22%20text-anchor%3D%22middle%22%3EVOUT%3C%2Ftext%3E%3Ctext%20x%3D%22210%22%20y%3D%2256%22%20text-anchor%3D%22middle%22%20fill%3D%22%23E99138%22%3ER4%3C%2Ftext%3E%3Ctext%20x%3D%22210%22%20y%3D%2294%22%20text-anchor%3D%22middle%22%3E100%20%CE%A9%3C%2Ftext%3E%3Ctext%20x%3D%22207%22%20y%3D%2239%22%20text-anchor%3D%22middle%22%20fill%3D%22%2345a078%22%3EIOUT%3C%2Ftext%3E%3Ctext%20x%3D%22260%22%20y%3D%22133%22%20text-anchor%3D%22end%22%20fill%3D%22%23E99138%22%3ERV1%3C%2Ftext%3E%3Ctext%20x%3D%22260%22%20y%3D%22149%22%20text-anchor%3D%22end%22%3E10%20k%CE%A9%3C%2Ftext%3E%3Ctext%20x%3D%22260%22%20y%3D%22165%22%20text-anchor%3D%22end%22%3ELOG%3C%2Ftext%3E%3Ctext%20x%3D%22335%22%20y%3D%22132%22%20text-anchor%3D%22end%22%3EWiper%3C%2Ftext%3E%3Ctext%20x%3D%22278%22%20y%3D%22230%22%20text-anchor%3D%22middle%22%3EGNDA%3C%2Ftext%3E%3Ctext%20x%3D%2290%22%20y%3D%22125%22%20text-anchor%3D%22middle%22%20fill%3D%22%23648de5%22%20font-size%3D%2210%22%3EFeedback%3C%2Ftext%3E%3C%2Fg%3E%3C%2Fsvg%3E)
##### 4.4.2.1 Equivalent Load Resistance

The output isolation resistor and
the unloaded potentiometer form
a series resistive load.

$$
R_L=R_4+R_{V1}
$$

$$
R_L=100+10000
$$
$$
R_L=10100
$$

##### 4.4.2.2 Peak Output Current

$$
V_{OUT,PK}\approx8.70596\ \mathrm V
$$

$$
I_{OUT,PK}=\frac{V_{OUT,PK}}{R_L}
$$
$$
I_{OUT,PK}=0,00086198 A \approx 0,86198 \ \mathrm{mA}
$$

The 10 kΩ datasheet load condition
is used as a preliminary reference.

Potentiometer tolerance and downstream
loading are excluded at this stage.

#### 4.4.3 Nominal Output Voltage Swing

For the 10 kΩ reference load:

$$
H_{OUT,+}=1.2\ \mathrm V
$$

$$
H_{OUT,-}=0.5\ \mathrm V
$$

##### 4.4.3.1 Positive Output Voltage Limit

$$
V_{OUT,HIGH}=V_{CC}-H_{OUT,+}
$$
$$
V_{OUT,HIGH,NOM}=12-1.2
$$
$$
V_{OUT,HIGH,NOM}=10.8 \ \mathrm{V}
$$

##### 4.4.3.2 Negative Output Voltage Limit

$$
V_{OUT,LOW}=V_{EE}+H_{OUT,-}
$$
$$
V_{OUT,LOW,NOM}=-12+0.5
$$
$$
V_{OUT,LOW,NOM}=-11.5 \ \mathrm{V}
$$

##### 4.4.3.3 Output Voltage Window

$$
V_{OUT,WINDOW}=
V_{OUT,HIGH,NOM}-V_{OUT,LOW,NOM}
$$
$$
V_{OUT,WINDOW}=22.3 \ \mathrm{V}
$$

##### 4.4.3.4 Output Voltage Window Center

$$
V_{OUT,CENTER}=
\frac{V_{OUT,HIGH,NOM}+V_{OUT,LOW,NOM}}{2}
$$
$$
V_{OUT,CENTER}=5.4 \ \mathrm{V}
$$

#### 4.4.4 Worst-Case Output Voltage Swing

The assumed supply voltage tolerance
is inherited from BRICK 002.

$$
V_{CC,MIN}=11.4\ \mathrm V
$$

$$
V_{EE,WC}=-11.4\ \mathrm V
$$

##### 4.4.4.1 Worst-Case Output Limits

$$
V_{OUT,HIGH,WC}=11.4-1.2
$$
$$
V_{OUT,HIGH,WC}=10.2 \ \mathrm {V}
$$

$$
V_{OUT,LOW,WC}=-11.4+0.5
$$
$$
V_{OUT,LOW,WC}=-10.9 \ \mathrm {V}
$$

##### 4.4.4.2 Worst-Case Output Margins

$$
M_{OUT,+,WC}=
V_{OUT,HIGH,WC}-V_{PK}
$$
$$
M_{OUT,+,WC}=1,49404 \ \mathrm{V}
$$

$$
M_{OUT,-,WC}=
-V_{PK}-V_{OUT,LOW,WC}
$$
$$
M_{OUT,-,WC}=2,19404 \ \mathrm{V}
$$

##### 4.4.4.3 Maximum Symmetrical Output Level

$$
V_{PK,OUT,WC}=
\min(V_{OUT,HIGH,WC},|V_{OUT,LOW,WC}|)
$$

$$
V_{RMS,OUT,WC}=
\frac{V_{PK,OUT,WC}}{\sqrt{2}}
$$
$$
V_{RMS,OUT,WC}=
\frac{10.2}{\sqrt{2}}
$$
$$
V_{RMS,OUT,WC}=7,21248917 \ \mathrm {V}
$$

$$
L_{OUT,WC}=20\log_{10}
\left(
\frac{V_{PK,OUT,WC}}{\sqrt{2}\cdot0.775}
\right)
$$
$$
L_{OUT,WC}=20\log_{10}
\left(
\frac{10.2}{\sqrt{2}\cdot0.775}
\right)
$$
$$
L_{OUT,WC}=19,37566943 \ \mathrm{dBu}
$$

The calculated level represents
a theoretical output voltage boundary,
not a guaranteed distortion-free level.

#### 4.4.5 Increased Output Loading
![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system%2C%20%26quot%3Bsystem-ui%26quot%3B%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20sans-serif%22%20font-weight%3D%22430%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb\(26%2C%2028%2C%2031\)%22%20viewBox%3D%220%200%20360%20224%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Ctext%20x%3D%2212%22%20y%3D%2223%22%20fill%3D%22currentColor%22%20font-size%3D%2211%22%3ESupply%20rails%3C%2Ftext%3E%3Crect%20x%3D%2271.70000000000002%22%20y%3D%2231%22%20width%3D%22216.59999999999997%22%20height%3D%2218%22%20rx%3D%223%22%20fill%3D%22%23909090%22%20opacity%3D%22.7%22%2F%3E%3Ctext%20x%3D%2271.70000000000002%22%20y%3D%2263%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%3E-11.40%3C%2Ftext%3E%3Ctext%20x%3D%22288.29999999999995%22%20y%3D%2263%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%3E%2B11.40%3C%2Ftext%3E%3Ctext%20x%3D%2212%22%20y%3D%2273%22%20fill%3D%22currentColor%22%20font-size%3D%2211%22%3EOutput%20voltage%20swing%3C%2Ftext%3E%3Crect%20x%3D%2276.45000000000002%22%20y%3D%2281%22%20width%3D%22200.45%22%20height%3D%2218%22%20rx%3D%223%22%20fill%3D%22%23648de5%22%20opacity%3D%22.7%22%2F%3E%3Ctext%20x%3D%2276.45000000000002%22%20y%3D%22113%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%3E-10.90%3C%2Ftext%3E%3Ctext%20x%3D%22276.9%22%20y%3D%22113%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%3E%2B10.20%3C%2Ftext%3E%3Ctext%20x%3D%2212%22%20y%3D%22123%22%20fill%3D%22currentColor%22%20font-size%3D%2211%22%3EInput%20common-mode%20range%3C%2Ftext%3E%3Crect%20x%3D%2295.45000000000002%22%20y%3D%22131%22%20width%3D%22159.59999999999997%22%20height%3D%2218%22%20rx%3D%223%22%20fill%3D%22%239473d6%22%20opacity%3D%22.7%22%2F%3E%3Ctext%20x%3D%2295.45000000000002%22%20y%3D%22163%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%3E-8.90%3C%2Ftext%3E%3Ctext%20x%3D%22255.04999999999998%22%20y%3D%22163%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%3E%2B7.90%3C%2Ftext%3E%3Ctext%20x%3D%2212%22%20y%3D%22173%22%20fill%3D%22currentColor%22%20font-size%3D%2211%22%3ERequired%20signal%20amplitude%3C%2Ftext%3E%3Crect%20x%3D%2297.29338000000001%22%20y%3D%22181%22%20width%3D%22165.41323999999997%22%20height%3D%2218%22%20rx%3D%223%22%20fill%3D%22%23E99138%22%20opacity%3D%22.7%22%2F%3E%3Ctext%20x%3D%2297.29338000000001%22%20y%3D%22213%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%3E-8.71%3C%2Ftext%3E%3Ctext%20x%3D%22262.70662%22%20y%3D%22213%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%3E%2B8.71%3C%2Ftext%3E%3Cline%20x1%3D%22180%22%20x2%3D%22180%22%20y1%3D%2231%22%20y2%3D%22200%22%20stroke%3D%22currentColor%22%20stroke-dasharray%3D%223%203%22%20opacity%3D%22.4%22%2F%3E%3Cline%20x1%3D%22262.70662%22%20x2%3D%22262.70662%22%20y1%3D%2250%22%20y2%3D%22200%22%20stroke%3D%22%23E99138%22%20stroke-dasharray%3D%223%203%22%2F%3E%3Cline%20x1%3D%2297.29338000000001%22%20x2%3D%2297.29338000000001%22%20y1%3D%2250%22%20y2%3D%22200%22%20stroke%3D%22%23E99138%22%20stroke-dasharray%3D%223%203%22%2F%3E%3C%2Fsvg%3E)
A hypothetical 2 kΩ effective output
load is evaluated for comparison.

$$
H_{OUT,+,2k}=1.5\ \mathrm V
$$
$$
H_{OUT,-,2k}=1.2\ \mathrm V
$$

$$
V_{OUT,HIGH,2k}=11.4-1.5
$$
$$
V_{OUT,HIGH,2k}=9.9 \ \mathrm{V}
$$

$$
V_{OUT,LOW,2k}=-11.4+1.2
$$
$$
V_{OUT,LOW,2k}=-10.2 \ \mathrm{V}
$$

$$
I_{OUT,PK,2k}=\frac{8.70596}{2000}
$$
$$
I_{OUT,PK,2k}=0,00435298 \ \mathrm{A} \approx 4,35298 \ \mathrm{mA}
$$

The 2 kΩ load does not represent
the current nominal circuit configuration.

#### 4.4.6 Minimum Required Supply Voltage

For the 10 kΩ reference load:

$$
V_{PK} = 8.70596
$$

$$
V_{CC,OUT,REQ}=V_{PK}+1.2
$$
$$
V_{CC,OUT,REQ}=9,90596 \ \mathrm{V}
$$

$$
|V_{EE,OUT,REQ}|=V_{PK}+0.5
$$
$$
|V_{EE,OUT,REQ}|=9,20596 \ \mathrm{V}
$$

Including the assumed ±5% supply
voltage tolerance:

$$
V_{RAIL,NOM,OUT,REQ}=
\frac{
\max(V_{CC,OUT,REQ},|V_{EE,OUT,REQ}|)
}{0.95}
$$
$$
V_{RAIL,NOM,OUT,REQ}=
\frac{
9,90596
}{0.95}
$$
$$
V_{RAIL,NOM,OUT,REQ}=10,42732632 \ \mathrm{V}
$$

This calculation considers output
voltage swing limitations only.

#### 4.4.7 Combined Operating Window

The input common-mode range and
output voltage swing must be
satisfied simultaneously.

$$
V_{LOW,COMB}=
\max(V_{CM,LOW},V_{OUT,LOW})
$$
$$
V_{LOW,COMB}=
\max(-8.9, \ -10.9)
$$
$$
V_{LOW,COMB}=-8.9 \ \mathrm{V}
$$

$$
V_{HIGH,COMB}=
\min(V_{CM,HIGH},V_{OUT,HIGH})
$$
$$
V_{HIGH,COMB}=
\min(7.9, \ 10.2)
$$
$$
V_{HIGH,COMB}=7.9 \ \mathrm{V}
$$

$$
V_{PK,COMB}=
\min(V_{HIGH,COMB},|V_{LOW,COMB}|)
$$
$$
V_{PK,COMB}=
\min(7.9, \ 8.9)
$$
$$
V_{PK,COMB}= 7.9 \ \mathrm{V}
$$

The combined nominal supply requirement
is determined by the more restrictive
operating condition.

$$
V_{RAIL,NOM,REQ}=
\max(
V_{RAIL,NOM,CM,REQ},
V_{RAIL,NOM,OUT,REQ}
)
$$
$$
V_{RAIL,NOM,REQ}=
\max(12.84837895,10.42732632
)
$$
$$
V_{RAIL,NOM,REQ}=12.84837895 \ \mathrm {V}
$$


The combined operating window represents
a preliminary static approximation.

Further verification must include:

- Actual supply voltage
- Downstream loading
- Potentiometer tolerance
- Input and output DC offsets
- Temperature-dependent behaviour
- Frequency-dependent output capability
- Distortion performance
- Additional engineering headroom

Final hardware approval remains pending.

$$
\boxed{R_L=10100\ \Omega}
$$

$$
\boxed{I_{OUT,PK}\approx0.86197624\ \mathrm{mA}}
$$

$$
\boxed{V_{OUT,HIGH,NOM}=10.8\ \mathrm V}
$$

$$
\boxed{V_{OUT,LOW,NOM}=-11.5\ \mathrm V}
$$

$$
\boxed{V_{OUT,WINDOW}=22.3\ \mathrm V}
$$

$$
\boxed{V_{OUT,CENTER}=-0.35\ \mathrm V}
$$

$$
\boxed{V_{OUT,HIGH,WC}=10.2\ \mathrm V}
$$

$$
\boxed{V_{OUT,LOW,WC}=-10.9\ \mathrm V}
$$

$$
\boxed{M_{OUT,+,WC}=1.49404\ \mathrm V}
$$

$$
\boxed{M_{OUT,-,WC}=2.19404\ \mathrm V}
$$

$$
\boxed{V_{PK,OUT,WC}=10.2\ \mathrm V}
$$

$$
\boxed{V_{RMS,OUT,WC}\approx7.21248917\ \mathrm V}
$$

$$
\boxed{L_{OUT,WC}\approx19.37566943\ \mathrm{dBu}}
$$

$$
\boxed{V_{OUT,HIGH,2k}=9.9\ \mathrm V}
$$

$$
\boxed{V_{OUT,LOW,2k}=-10.2\ \mathrm V}
$$

$$
\boxed{I_{OUT,PK,2k}=4.35298\ \mathrm{mA}}
$$

$$
\boxed{V_{RAIL,NOM,OUT,REQ}\approx10.42732632\ \mathrm V}
$$

##### Combined Lower Limit

$$
V_{LOW,COMB,WC}=\max(-8.9,-10.9)
$$

$$
\boxed{V_{LOW,COMB,WC}=-8.9\ \mathrm V}
$$

##### Combined Upper Limit

$$
V_{HIGH,COMB,WC}=\min(7.9,10.2)
$$

$$
\boxed{V_{HIGH,COMB,WC}=7.9\ \mathrm V}
$$

##### Combined Signal Amplitude

$$
V_{PK,COMB,WC}=\min(7.9,8.9)
$$

$$
\boxed{V_{PK,COMB,WC}=7.9\ \mathrm V}
$$

##### Combined Supply Requirement

$$
V_{RAIL,NOM,REQ}=
\max(12.84837895,10.42732632)
$$

$$
\boxed{V_{RAIL,NOM,REQ}\approx12.84837895\ \mathrm V}
$$

#### 4.4.8 Engineering Evaluation

The nominal equivalent output load
is 10.1 kΩ, assuming an unloaded
potentiometer wiper.

The required peak output current
is approximately 0.862 mA.

The preliminary output voltage swing
analysis indicates sufficient output
voltage headroom under the assumed
supply voltage tolerance.

| Parameter | Common-mode | Output swing |
|---|---:|---:|
| WC upper limit | 7.9 V | 10.2 V |
| WC lower limit | -8.9 V | -10.9 V |
| WC positive margin | -0.80596 V | 1.49404 V |
| WC negative margin | 0.19404 V | 2.19404 V |
| Symmetrical level boundary | 17.156 dBu | 19.376 dBu |
| Required nominal rail magnitude | 12.848 V | 10.427 V |

The combined operating window is
determined by the intersection of
the input common-mode range and
the output voltage swing range.

The input common-mode voltage range
is the dominant limiting condition
in the evaluated static model.

The calculated output voltage window
center does not represent an actual
output DC offset voltage.

Increasing output current capability
alone would not resolve the identified
input common-mode limitation.

The calculated minimum nominal
symmetrical supply voltage remains:

$$
\boxed{V_{RAIL,NOM,REQ}\approx12.84838\ \mathrm V}
$$

This theoretical minimum excludes
additional engineering headroom.

Further verification is required:

- Actual supply voltage characteristics
- Potentiometer tolerance
- Downstream input impedance
- Capacitive loading
- Temperature-dependent behaviour
- Input and output DC offsets
- Distortion performance
- External protection compatibility

Preliminary mathematical analysis
completed.

Final component and supply voltage
approval remains pending.
### 4.5 Input Bias Current and DC Offset

#### 4.5.1 Input Bias Current Theory
![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system%2C%20%26quot%3Bsystem-ui%26quot%3B%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20sans-serif%22%20font-weight%3D%22430%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb\(26%2C%2028%2C%2031\)%22%20viewBox%3D%220%200%20350%20215%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Cg%20fill%3D%22none%22%20stroke%3D%22currentColor%22%20stroke-width%3D%221.6%22%20stroke-linejoin%3D%22round%22%3E%3Cpath%20d%3D%22M25%2065%20H49%20M100%2065%20H174%20M174%2037%20V137%20L264%2087%20Z%20M264%2087%20H326%22%2F%3E%3Crect%20x%3D%2249%22%20y%3D%2257%22%20width%3D%2251%22%20height%3D%2216%22%2F%3E%3Cpath%20d%3D%22M125%2065%20V112%20M125%20160%20V183%22%2F%3E%3Crect%20x%3D%22117%22%20y%3D%22112%22%20width%3D%2216%22%20height%3D%2248%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222%22%2F%3E%3Cpath%20d%3D%22M111%20183%20H139%20M116%20189%20H134%20M121%20195%20H129%22%2F%3E%3Cpath%20d%3D%22M288%2087%20V153%20H159%20V110%20H174%22%2F%3E%3Cpath%20d%3D%22M137%2049%20H169%20M162%2044%20L169%2049%20L162%2054%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222%22%2F%3E%3Ccircle%20cx%3D%22125%22%20cy%3D%2265%22%20r%3D%223%22%20fill%3D%22currentColor%22%2F%3E%3Ccircle%20cx%3D%22288%22%20cy%3D%2287%22%20r%3D%223%22%20fill%3D%22currentColor%22%2F%3E%3C%2Fg%3E%3Cg%20fill%3D%22currentColor%22%20font-size%3D%2211%22%3E%3Ctext%20x%3D%2225%22%20y%3D%2235%22%3EV_IN%3C%2Ftext%3E%3Ctext%20x%3D%2274%22%20y%3D%2249%22%20text-anchor%3D%22middle%22%3ER3%3C%2Ftext%3E%3Ctext%20x%3D%2274%22%20y%3D%2287%22%20text-anchor%3D%22middle%22%3E4.7%20k%CE%A9%3C%2Ftext%3E%3Ctext%20x%3D%22153%22%20y%3D%2238%22%20text-anchor%3D%22middle%22%20fill%3D%22%23E99138%22%3EI_B%2B%3C%2Ftext%3E%3Ctext%20x%3D%22107%22%20y%3D%22128%22%20text-anchor%3D%22end%22%20fill%3D%22%23E99138%22%3ER5%3C%2Ftext%3E%3Ctext%20x%3D%22107%22%20y%3D%22145%22%20text-anchor%3D%22end%22%3E10%20M%CE%A9%3C%2Ftext%3E%3Ctext%20x%3D%22181%22%20y%3D%2270%22%20font-size%3D%2216%22%3E%2B%3C%2Ftext%3E%3Ctext%20x%3D%22181%22%20y%3D%22115%22%20font-size%3D%2216%22%3E%E2%88%92%3C%2Ftext%3E%3Ctext%20x%3D%22215%22%20y%3D%2292%22%20text-anchor%3D%22middle%22%3EOPA2134%3C%2Ftext%3E%3Ctext%20x%3D%22215%22%20y%3D%2227%22%20text-anchor%3D%22middle%22%20fill%3D%22%23E99138%22%20font-weight%3D%22bold%22%3EU1A%3C%2Ftext%3E%3Ctext%20x%3D%22326%22%20y%3D%2275%22%20text-anchor%3D%22end%22%3EV_OUT%3C%2Ftext%3E%3Ctext%20x%3D%22125%22%20y%3D%22211%22%20text-anchor%3D%22middle%22%3EGNDA%3C%2Ftext%3E%3Ctext%20x%3D%22223%22%20y%3D%22170%22%20text-anchor%3D%22middle%22%20fill%3D%22%23648de5%22%3EUnity%20feedback%3C%2Ftext%3E%3C%2Fg%3E%3C%2Fsvg%3E)
Real operational amplifiers exhibit
non-zero input bias currents.

The input bias current flowing through
the equivalent DC source resistance
produces an input voltage error.

For a unity-gain buffer, the magnitude
of the resulting voltage error is:

$$
\boxed{|V_{IB}|=|I_B|R_{TH}}
$$

The actual voltage polarity depends
on the direction of the bias current.

#### 4.5.2 Datasheet Characteristics

Reference:
Texas Instruments SBOS058B,
Section 5.7, pages 7-8.

| Parameter | Typical | Maximum |
|---|---:|---:|
| Input bias current (25 °C) | ±5 pA | ±100 pA |
| Input bias current (-40 to +85 °C) | - | ±5 nA |
| Input offset current (25 °C) | ±2 pA | ±50 pA |
| Input offset voltage (25 °C) | ±1 mV | ±3.5 mV |
| Input offset voltage drift | ±2 µV/°C | - |

Typical values are not guaranteed limits.

Input offset current is not added
independently to the input bias
current error.

#### 4.5.3 Effective DC Input Resistance
Line mode:
![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system%2C%20%26quot%3Bsystem-ui%26quot%3B%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20sans-serif%22%20font-weight%3D%22430%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb\(26%2C%2028%2C%2031\)%22%20viewBox%3D%220%200%20320%20125%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Cg%20fill%3D%22none%22%20stroke%3D%22currentColor%22%20stroke-width%3D%221.5%22%3E%3Cpath%20d%3D%22M35%2032%20H73%20M123%2032%20H213%20H302%22%2F%3E%3Crect%20x%3D%2273%22%20y%3D%2224%22%20width%3D%2250%22%20height%3D%2216%22%2F%3E%3Cpath%20d%3D%22M213%2032%20V55%20M213%2095%20V108%22%2F%3E%3Crect%20x%3D%22206%22%20y%3D%2255%22%20width%3D%2214%22%20height%3D%2240%22%20stroke%3D%22%23E99138%22%2F%3E%3Cpath%20d%3D%22M201%20108%20H225%20M205%20113%20H221%20M209%20118%20H217%22%2F%3E%3Cpath%20d%3D%22M35%2032%20V55%20M35%2095%20V108%22%2F%3E%3Crect%20x%3D%2228%22%20y%3D%2255%22%20width%3D%2214%22%20height%3D%2240%22%2F%3E%3Cpath%20d%3D%22M23%20108%20H47%20M27%20113%20H43%20M31%20118%20H39%22%2F%3E%3Ccircle%20cx%3D%22213%22%20cy%3D%2232%22%20r%3D%223%22%20fill%3D%22currentColor%22%2F%3E%3C%2Fg%3E%3Cg%20fill%3D%22currentColor%22%20font-size%3D%2210%22%3E%3Ctext%20x%3D%2298%22%20y%3D%2215%22%20text-anchor%3D%22middle%22%3ER3%20%C2%B7%204.7%20k%CE%A9%3C%2Ftext%3E%3Ctext%20x%3D%22302%22%20y%3D%2222%22%20text-anchor%3D%22end%22%3EU1A%20\(%2B\)%3C%2Ftext%3E%3Ctext%20x%3D%22228%22%20y%3D%2272%22%20fill%3D%22%23E99138%22%3ER5%3C%2Ftext%3E%3Ctext%20x%3D%22228%22%20y%3D%2286%22%3E10%20M%CE%A9%3C%2Ftext%3E%3Ctext%20x%3D%2252%22%20y%3D%2289%22%3ER1%20%C2%B7%2012%20k%CE%A9%3C%2Ftext%3E%3C%2Fg%3E%3C%2Fsvg%3E)

Hi-Z mode:
![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system%2C%20%26quot%3Bsystem-ui%26quot%3B%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20sans-serif%22%20font-weight%3D%22430%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb\(26%2C%2028%2C%2031\)%22%20viewBox%3D%220%200%20320%20125%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Cg%20fill%3D%22none%22%20stroke%3D%22currentColor%22%20stroke-width%3D%221.5%22%3E%3Cpath%20d%3D%22M35%2032%20H73%20M123%2032%20H213%20H302%22%2F%3E%3Crect%20x%3D%2273%22%20y%3D%2224%22%20width%3D%2250%22%20height%3D%2216%22%2F%3E%3Cpath%20d%3D%22M213%2032%20V55%20M213%2095%20V108%22%2F%3E%3Crect%20x%3D%22206%22%20y%3D%2255%22%20width%3D%2214%22%20height%3D%2240%22%20stroke%3D%22%23E99138%22%2F%3E%3Cpath%20d%3D%22M201%20108%20H225%20M205%20113%20H221%20M209%20118%20H217%22%2F%3E%3Cpath%20d%3D%22M35%2032%20V55%20M35%2095%20V108%22%2F%3E%3Crect%20x%3D%2228%22%20y%3D%2255%22%20width%3D%2214%22%20height%3D%2240%22%2F%3E%3Cpath%20d%3D%22M23%20108%20H47%20M27%20113%20H43%20M31%20118%20H39%22%2F%3E%3Ccircle%20cx%3D%22213%22%20cy%3D%2232%22%20r%3D%223%22%20fill%3D%22currentColor%22%2F%3E%3C%2Fg%3E%3Cg%20fill%3D%22currentColor%22%20font-size%3D%2210%22%3E%3Ctext%20x%3D%2298%22%20y%3D%2215%22%20text-anchor%3D%22middle%22%3ER3%20%C2%B7%204.7%20k%CE%A9%3C%2Ftext%3E%3Ctext%20x%3D%22302%22%20y%3D%2222%22%20text-anchor%3D%22end%22%3EU1A%20\(%2B\)%3C%2Ftext%3E%3Ctext%20x%3D%22228%22%20y%3D%2272%22%20fill%3D%22%23E99138%22%3ER5%3C%2Ftext%3E%3Ctext%20x%3D%22228%22%20y%3D%2286%22%3E10%20M%CE%A9%3C%2Ftext%3E%3Ctext%20x%3D%2252%22%20y%3D%2289%22%3ER2%20%C2%B7%20100%20k%CE%A9%3C%2Ftext%3E%3C%2Fg%3E%3C%2Fsvg%3E)

Switch transition:
![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system%2C%20%26quot%3Bsystem-ui%26quot%3B%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20sans-serif%22%20font-weight%3D%22430%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb\(26%2C%2028%2C%2031\)%22%20viewBox%3D%220%200%20320%20125%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Cg%20fill%3D%22none%22%20stroke%3D%22currentColor%22%20stroke-width%3D%221.5%22%3E%3Cpath%20d%3D%22M35%2032%20H73%20M123%2032%20H213%20H302%22%2F%3E%3Crect%20x%3D%2273%22%20y%3D%2224%22%20width%3D%2250%22%20height%3D%2216%22%2F%3E%3Cpath%20d%3D%22M213%2032%20V55%20M213%2095%20V108%22%2F%3E%3Crect%20x%3D%22206%22%20y%3D%2255%22%20width%3D%2214%22%20height%3D%2240%22%20stroke%3D%22%23E99138%22%2F%3E%3Cpath%20d%3D%22M201%20108%20H225%20M205%20113%20H221%20M209%20118%20H217%22%2F%3E%3Cpath%20d%3D%22M35%2032%20V45%20M35%2045%20L50%2065%22%2F%3E%3Ccircle%20cx%3D%2235%22%20cy%3D%2275%22%20r%3D%222.5%22%2F%3E%3Ccircle%20cx%3D%22213%22%20cy%3D%2232%22%20r%3D%223%22%20fill%3D%22currentColor%22%2F%3E%3C%2Fg%3E%3Cg%20fill%3D%22currentColor%22%20font-size%3D%2210%22%3E%3Ctext%20x%3D%2298%22%20y%3D%2215%22%20text-anchor%3D%22middle%22%3ER3%20%C2%B7%204.7%20k%CE%A9%3C%2Ftext%3E%3Ctext%20x%3D%22302%22%20y%3D%2222%22%20text-anchor%3D%22end%22%3EU1A%20\(%2B\)%3C%2Ftext%3E%3Ctext%20x%3D%22228%22%20y%3D%2272%22%20fill%3D%22%23E99138%22%3ER5%3C%2Ftext%3E%3Ctext%20x%3D%22228%22%20y%3D%2286%22%3E10%20M%CE%A9%3C%2Ftext%3E%3Ctext%20x%3D%2252%22%20y%3D%2289%22%3EDisconnected%3C%2Ftext%3E%3C%2Fg%3E%3C%2Fsvg%3E)

The input coupling capacitors are
treated as open circuits under
steady-state DC conditions.

The equivalent input resistances
are inherited from BRICK 002,
Section 4.9.

##### 4.5.3.1 LINE Mode

$$
R_{TH,LINE}=R_5\parallel(R_3+R_1)
$$

$$
\boxed{R_{TH,LINE}\approx16672.1575\ \Omega}
$$

##### 4.5.3.2 HI-Z Mode

$$
R_{TH,HIZ}=R_5\parallel(R_3+R_2)
$$

$$
\boxed{R_{TH,HIZ}\approx103615.1494\ \Omega}
$$

##### 4.5.3.3 Switch Transition

During a break-before-make transition,
both input branches may be disconnected.

The R5 resistor maintains a DC
reference path to GNDA.

$$
\boxed{R_{TH,OPEN}=10\ \mathrm{M\Omega}}
$$

This is a steady-state approximation.

Actual switching transients depend
on capacitance, leakage currents
and switch transition duration.

#### 4.5.4 Typical Input Bias Current Analysis

$$
I_{B,TYP}=5\cdot10^{-12}\ \mathrm A
=5\ \mathrm{pA}
$$

$$
|V_{IB,LINE,TYP}|=I_{B,TYP}R_{TH,LINE}
$$

$$
\boxed{|V_{IB,LINE,TYP}|\approx0.083361\ \mu\mathrm V}
$$

$$
|V_{IB,HIZ,TYP}|=I_{B,TYP}R_{TH,HIZ}
$$

$$
\boxed{|V_{IB,HIZ,TYP}|\approx0.518076\ \mu\mathrm V}
$$

$$
|V_{IB,OPEN,TYP}|=I_{B,TYP}R_{TH,OPEN}
$$

$$
\boxed{|V_{IB,OPEN,TYP}|=50\ \mu\mathrm V}
$$

#### 4.5.5 Maximum Input Bias Current Analysis

For the 25 °C reference condition:

$$
I_{B,MAX}=100\cdot10^{-12}\ \mathrm A
=100\ \mathrm{pA}
$$

$$
|V_{IB,LINE,MAX}|=I_{B,MAX}R_{TH,LINE}
$$

$$
\boxed{|V_{IB,LINE,MAX}|\approx1.667216\ \mu\mathrm V}
$$

$$
|V_{IB,HIZ,MAX}|=I_{B,MAX}R_{TH,HIZ}
$$

$$
\boxed{|V_{IB,HIZ,MAX}|\approx10.361515\ \mu\mathrm V}
$$

$$
|V_{IB,OPEN,MAX}|=I_{B,MAX}R_{TH,OPEN}
$$

$$
\boxed{|V_{IB,OPEN,MAX}|=1000\ \mu\mathrm V=1\ \mathrm{mV}}
$$

#### 4.5.6 Temperature-Dependent Bias Current

$$
I_{B,TEMP,MAX}=5\cdot10^{-9}\ \mathrm A
=5\ \mathrm{nA}
$$

##### 4.5.6.1 Bias Current Comparison

$$
K_{IB,TEMP}=
\frac{I_{B,TEMP,MAX}}{I_{B,TYP}}
$$

$$
\boxed{K_{IB,TEMP}=1000}
$$

##### 4.5.6.2 Temperature Range Analysis

$$
|V_{IB,LINE,TEMP}|=
I_{B,TEMP,MAX}R_{TH,LINE}
$$
$$
|V_{IB,LINE,TEMP}|=0,00008336 \ \mathrm{V} \approx 83.36 \micro V
$$

$$
|V_{IB,HIZ,TEMP}|=
I_{B,TEMP,MAX}R_{TH,HIZ}
$$
$$
|V_{IB,HIZ,TEMP}|= 0,00051808 \ \mathrm {V} \approx 518.08 \micro V
$$

$$
|V_{IB,OPEN,TEMP}|=
I_{B,TEMP,MAX}R_{TH,OPEN}
$$
$$
|V_{IB,OPEN,TEMP}|= 0,05 \ \mathrm {V} \approx 50000 \micro V
$$

The calculations represent bias
current sensitivity using the
specified reference current limits.

They do not represent the actual
temperature-dependent offset of
an individual device.

#### 4.5.7 Input Offset Voltage
![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system%2C%20%26quot%3Bsystem-ui%26quot%3B%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20sans-serif%22%20font-weight%3D%22430%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb\(26%2C%2028%2C%2031\)%22%20viewBox%3D%220%200%20350%20175%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Cg%20fill%3D%22none%22%20stroke%3D%22currentColor%22%20stroke-width%3D%221.6%22%3E%3Cpath%20d%3D%22M15%2050%20H58%20M98%2050%20H150%20M150%2025%20V125%20L240%2075%20Z%20M240%2075%20H329%22%2F%3E%3Ccircle%20cx%3D%2278%22%20cy%3D%2250%22%20r%3D%2220%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222%22%2F%3E%3Cpath%20d%3D%22M70%2045%20V55%20M65%2050%20H75%20M82%2050%20H91%22%20stroke%3D%22%23E99138%22%2F%3E%3Cpath%20d%3D%22M282%2075%20V144%20H129%20V100%20H150%22%20stroke%3D%22%23648de5%22%2F%3E%3Ccircle%20cx%3D%22282%22%20cy%3D%2275%22%20r%3D%223%22%20fill%3D%22currentColor%22%2F%3E%3C%2Fg%3E%3Cg%20fill%3D%22currentColor%22%20font-size%3D%2211%22%3E%3Ctext%20x%3D%2215%22%20y%3D%2237%22%3EV_IN%3C%2Ftext%3E%3Ctext%20x%3D%2278%22%20y%3D%2217%22%20text-anchor%3D%22middle%22%20fill%3D%22%23E99138%22%3EV_OS%3C%2Ftext%3E%3Ctext%20x%3D%2278%22%20y%3D%2284%22%20text-anchor%3D%22middle%22%20fill%3D%22%23E99138%22%3EOffset%20model%3C%2Ftext%3E%3Ctext%20x%3D%22158%22%20y%3D%2256%22%20font-size%3D%2216%22%3E%2B%3C%2Ftext%3E%3Ctext%20x%3D%22158%22%20y%3D%22106%22%20font-size%3D%2216%22%3E%E2%88%92%3C%2Ftext%3E%3Ctext%20x%3D%22192%22%20y%3D%2280%22%20text-anchor%3D%22middle%22%3EOPA2134%3C%2Ftext%3E%3Ctext%20x%3D%22329%22%20y%3D%2262%22%20text-anchor%3D%22end%22%3EV_OUT%3C%2Ftext%3E%3Ctext%20x%3D%22205%22%20y%3D%22163%22%20text-anchor%3D%22middle%22%20fill%3D%22%23648de5%22%3ENoise%20gain%20%3D%201%3C%2Ftext%3E%3C%2Fg%3E%3C%2Fsvg%3E)
Internal device mismatch produces
an equivalent differential input
offset voltage.

For a voltage follower:

$$
A_{NG}=1
$$

$$
V_{OUT,OS}\approx V_{OS}A_{NG}
$$

$$
\boxed{V_{OUT,OS,TYP}\approx\pm1\ \mathrm{mV}}
$$

$$
\boxed{V_{OUT,OS,MAX}\approx\pm3.5\ \mathrm{mV}}
$$

The maximum offset voltage applies
to the 25 °C datasheet reference
condition.

#### 4.5.8 Input Offset Voltage Drift

The typical input offset voltage
drift magnitude is:

$$
\alpha_{OS}=2\ \mu\mathrm V/^\circ\mathrm C
$$

For an assumed temperature
variation from 25 °C to 85 °C:

$$
\Delta T=85-25
$$

$$
|\Delta V_{OS}|=\alpha_{OS}|\Delta T|
$$
$$
|\Delta V_{OS}|= 120 \micro V
$$

This simplified linear model uses
the typical offset voltage drift.

It does not establish a guaranteed
maximum offset over temperature.

#### 4.5.9 Combined DC Offset Analysis

A conservative 25 °C reference model
assumes that input bias current and
input offset voltage errors have
the same polarity.

$$
|V_{DC,MAX}|\approx
|V_{OS,MAX}|+|I_{B,MAX}|R_{TH}
$$
##### 4.5.9.1 LINE Mode

$$
|V_{DC,LINE,MAX}|\approx
|V_{OS,MAX}|+|V_{IB,LINE,MAX}|
$$

$$
|V_{IB,LINE,MAX}|\approx
1.667216\ \mu\mathrm V
=0.001667216\ \mathrm{mV}
$$

$$
|V_{DC,LINE,MAX}|\approx
3.5+0.001667216
$$

$$
\boxed{|V_{DC,LINE,MAX}|\approx
3.501667\ \mathrm{mV}}
$$

##### 4.5.9.2 HI-Z Mode

$$
|V_{DC,HIZ,MAX}|\approx
|V_{OS,MAX}|+|V_{IB,HIZ,MAX}|
$$

$$
|V_{IB,HIZ,MAX}|\approx
10.361515\ \mu\mathrm V
=0.010361515\ \mathrm{mV}
$$

$$
|V_{DC,HIZ,MAX}|\approx
3.5+0.010361515
$$

$$
\boxed{|V_{DC,HIZ,MAX}|\approx
3.510362\ \mathrm{mV}}
$$

##### 4.5.9.3 Switch Transition

$$
|V_{DC,OPEN,MAX}|\approx
|V_{OS,MAX}|+|V_{IB,OPEN,MAX}|
$$

$$
|V_{IB,OPEN,MAX}|=
1000\ \mu\mathrm V
=1\ \mathrm{mV}
$$

$$
|V_{DC,OPEN,MAX}|\approx3.5+1
$$

$$
\boxed{|V_{DC,OPEN,MAX}|\approx
4.5\ \mathrm{mV}}
$$

The combined DC offset model excludes:

- External protection diode leakage
- Coupling capacitor leakage
- PCB surface leakage
- Finite input impedance
- Feedback path resistance
- Resistor tolerance
- Supply voltage variation
- Common-mode rejection limitations
- Switching transients

The external protection network
will be included in the subsequent
combined worst-case analysis.

Final R5 component approval
remains pending.

$$
\boxed{V_{IB,LINE,TYP}\approx0.083361\ \mu\mathrm V}
$$

$$
\boxed{V_{IB,HIZ,TYP}\approx0.518076\ \mu\mathrm V}
$$

$$
\boxed{V_{IB,OPEN,TYP}=50\ \mu\mathrm V}
$$

$$
\boxed{V_{IB,LINE,MAX}\approx1.667216\ \mu\mathrm V}
$$

$$
\boxed{V_{IB,HIZ,MAX}\approx10.361515\ \mu\mathrm V}
$$

$$
\boxed{V_{IB,OPEN,MAX}=1000\ \mu\mathrm V}
$$

$$
\boxed{K_{IB,TEMP}=1000}
$$

$$
\boxed{V_{IB,LINE,TEMP}\approx0.083361\ \mathrm{mV}}
$$

$$
\boxed{V_{IB,HIZ,TEMP}\approx0.518076\ \mathrm{mV}}
$$

$$
\boxed{V_{IB,OPEN,TEMP}=50\ \mathrm{mV}}
$$

$$
\boxed{\Delta T=60\ ^\circ\mathrm C}
$$

$$
\boxed{|\Delta V_{OS}|=120\ \mu\mathrm V}
$$

$$
\boxed{V_{DC,LINE,MAX}\approx3.501667\ \mathrm{mV}}
$$

$$
\boxed{V_{DC,HIZ,MAX}\approx3.510362\ \mathrm{mV}}
$$

$$
\boxed{V_{DC,OPEN,MAX}\approx4.5\ \mathrm{mV}}
$$

#### 4.5.10 Engineering Evaluation

The input bias current analysis
produces the following voltage
error magnitudes:

| Mode | 5 pA | 100 pA | 5 nA |
|---|---:|---:|---:|
| LINE | 0.083361 µV | 1.667216 µV | 83.360787 µV |
| HI-Z | 0.518076 µV | 10.361515 µV | 518.075747 µV |
| OPEN | 50 µV | 1000 µV | 50000 µV |

Under the 25 °C reference conditions,
the intrinsic input offset voltage
dominates the evaluated operational
amplifier DC error sources during
normal LINE and HI-Z operation.

The combined DC offset reference
model produces the following results:

| Mode | Combined DC offset magnitude |
|---|---:|
| LINE | 3.501667 mV |
| HI-Z | 3.510362 mV |
| OPEN | 4.5 mV |

The 10 MΩ bias return resistor
maintains a DC reference path during
a break-before-make switch transition.

However, the high equivalent input
resistance increases sensitivity to
external leakage currents.

##### Cross-Brick Leakage Sensitivity

Using the hypothetical net diode
leakage current from BRICK 002:

$$
I_{LEAK}=0.5\ \mu\mathrm A
$$

$$
V_{LEAK,OPEN}=I_{LEAK}R_5
$$

$$
\boxed{V_{LEAK,OPEN}=5\ \mathrm V}
$$

The ratio between the hypothetical
diode leakage error and the maximum
25 °C bias current error is:

$$
K_{LEAK/IB}=\frac{5}{0.001}
$$

$$
\boxed{K_{LEAK/IB}=5000}
$$

This simplified steady-state model
does not predict the actual voltage
during a switching transition.

The external protection network may
dominate the total input DC error.

Further verification is required:

- External diode leakage mismatch
- Coupling capacitor leakage
- PCB surface leakage
- Actual input bias current
- Actual operating temperature
- Switch transition duration
- Input node capacitance
- Switching noise and audible pops
- Combined common-mode headroom
- Alternative R5 resistance values

The 10 MΩ resistor remains a
preliminary component candidate.

Preliminary mathematical analysis
completed.

Final component approval remains
pending.
### 4.6 Input Impedance Analysis

#### 4.6.1 Input Impedance Theory

The input impedance of a real
operational amplifier includes
resistive and capacitive components.

Differential input impedance and
common-mode input impedance must
be distinguished.

For an ideal unity-gain buffer,
the differential input voltage
approaches zero.

The common-mode input impedance
is used as the primary loading
model in this preliminary analysis.

#### 4.6.2 Datasheet Input Impedance

Reference:
Texas Instruments SBOS058B,
Section 5.7, page 7.

| Parameter | Typical value |
|---|---:|
| Differential input resistance | 10 TΩ |
| Differential input capacitance | 8 pF |
| Common-mode input resistance | 10 TΩ |
| Common-mode input capacitance | 6 pF |

$$
R_{CM}=10^{13}\ \Omega
$$

$$
C_{CM}=6\cdot10^{-12}\ \mathrm F
$$

The datasheet reference conditions
include a ±15 V supply.

Typical values are not guaranteed
worst-case limits.

The differential impedance is
neglected under the ideal
unity-feedback approximation.

#### 4.6.3 Effective DC Input Resistance

The bias return resistor and the
equivalent common-mode resistance
form a parallel resistive network.

$$
R_{IN,BUF}=R_5\parallel R_{CM}
$$

$$
R_{IN,BUF}=
\frac{R_5R_{CM}}{R_5+R_{CM}}
$$

$$
R_{IN,BUF}=
\frac{10^7\cdot10^{13}}{10^7+10^{13}}
$$
$$
R_{IN,BUF}=
\frac{1e20}{10 000 010 000 000}
$$
$$
R_{IN,BUF}=9 999 990,00001\ \Omega
$$

##### 4.6.3.1 Input Resistance Reduction

$$
K_{R,ERR}=
\frac{R_5-R_{IN,BUF}}{R_5}\cdot100\%
$$
$$
K_{R,ERR}=
\frac{10^7-9 999 990,00001}{10^7}\cdot100\%
$$
$$
K_{R,ERR}=
\frac{9,99999}{10^7}\cdot100\%
$$
$$
K_{R,ERR}=0,0001 \%
$$

#### 4.6.4 Frequency-Dependent Input Impedance

The capacitive reactance is:

$$
X_C=\frac{1}{2\pi fC}
$$
$$
R_{CM}=10^{13}\ \Omega
$$
$$
C_{CM}=6\cdot10^{-12}\ \mathrm F
$$

At the intended Nyquist frequency:

$$
f_N=13020\ \mathrm{Hz}
$$

$$
X_{CM,N}=
\frac{1}{2\pi f_N C_{CM}}
$$
$$
X_{CM,N}=
\frac{1}{2\pi \cdot 0,00000008}
$$
$$
X_{CM,N}=
\frac{1}{0,00000049}
$$
$$
X_{CM,N}=2 037 313,65965048 \ \Omega
$$

##### 4.6.4.1 Combined Input Capacitance

The protection diode capacitances
are inherited from BRICK 002.

Reference:
Vishay BAT42/BAT43,
Document 85660, page 2.

$$
C_{D1}=C_{D2}=7\ \mathrm{pF}
$$

The diode capacitance reference
condition is 1 V reverse bias
and 1 MHz test frequency.

$$
C_{IN,TOTAL}=C_{D1}+C_{D2}+C_{CM}
$$

$$
C_{IN,TOTAL}=7+7+6
$$
$$
C_{IN,TOTAL}=20 \ \mathrm{pF}
$$

The diode capacitances are treated
as constant in this preliminary
small-signal model.

The supply rails are assumed to
represent ideal AC ground nodes.

##### 4.6.4.2 Input Impedance Magnitude

The input network is represented
by a parallel RC equivalent circuit.


$$
|Z_{IN}(f_{20Hz})|=
\frac{R_{IN,BUF}}
{\sqrt{1+(2\pi fR_{IN,BUF}C_{IN,TOTAL})^2}}
$$
$$
|Z_{IN}(f_{20Hz})|=
\frac{9 999 990,00001\Omega}
{\sqrt{1+(2\pi \cdot 20 \mathrm{Hz} \cdot 9 999 990,00001 \cdot 0.00000000002 \mathrm{F})^2}}
$$
$$
|Z_{IN}(f_{20Hz})|=
\frac{9 999 990,00001\Omega}
{\sqrt{1+(0,02513272)^2}}
$$
$$
|Z_{IN}(f_{20Hz})|=9 996 833,23148548 \Omega
$$


$$
|Z_{IN}(f_{1kHz})|=
\frac{R_{IN,BUF}}
{\sqrt{1+(2\pi fR_{IN,BUF}C_{IN,TOTAL})^2}}
$$
$$
|Z_{IN}(f_{1kHz})|=
\frac{9 999 990,00001\Omega}
{\sqrt{1+(2\pi \cdot 1000 \mathrm{Hz} \cdot 9 999 990,00001 \cdot 0.00000000002 \mathrm{F})^2}}
$$
$$
|Z_{IN}(f_{1kHz})|=
\frac{9 999 990,00001\Omega}
{1,6059681}
$$
$$
|Z_{IN}(f_{1kHz})|=6 226 767,50871064 \Omega
$$


$$
|Z_{IN}(f_{Nyquist})|=
\frac{R_{IN,BUF}}
{\sqrt{1+(2\pi fR_{IN,BUF}C_{IN,TOTAL})^2}}
$$
$$
|Z_{IN}(f_{Nyquist})|=
\frac{9 999 990,00001\Omega}
{\sqrt{1+(2\pi \cdot 13020 \mathrm{Hz} \cdot 9 999 990,00001 \cdot 0.00000000002 \mathrm{F})^2}}
$$
$$
|Z_{IN}(f_{Nyquist})|=
\frac{9 999 990,00001\Omega}
{16,39192943}
$$
$$
|Z_{IN}(f_{Nyquist})|= 610 055,70114573 \Omega
$$

The impedance magnitude is evaluated
at the following frequencies:

- 20 Hz
- 1000 Hz
- 13020 Hz

#### 4.6.5 Input Network Attenuation

##### 4.6.5.1 Resistive Insertion Loss

The protection resistor and buffer
input resistance form a voltage divider.

$$
R_{IN,BUF} = 9 999 990,00001 \Omega
$$
$$
R_3 = 4700 \Omega
$$


$$
A_{IN,0}=
\frac{R_{IN,BUF}}{R_3+R_{IN,BUF}}
$$
$$
A_{IN,0}=
\frac{9 999 990,00001 \Omega}{4700\Omega+9 999 990,00001\Omega}
$$
$$
A_{IN,0}=0,99953022
$$

$$
L_{IN,0}=20\log_{10}(A_{IN,0})
$$
$$
L_{IN,0}=-0,00408141 \ \mathrm{dB}
$$

##### 4.6.5.2 Input Network Cutoff Frequency

For an ideal zero-impedance source
driving the node preceding R3:

$$
R_{TH,AC}=R_3\parallel R_{IN,BUF}
$$

$$
R_{TH,AC}=
\frac{R_3R_{IN,BUF}}{R_3+R_{IN,BUF}}
$$
$$
R_{TH,AC}=
\frac{46 999 953 000,047}{10 004 690,00001}
$$
$$
R_{TH,AC}=4697,79203554\Omega
$$

$$
f_{C,IN}=
\frac{1}{2\pi R_{TH,AC}C_{IN,TOTAL}}
$$
$$
f_{C,IN}=
\frac{1}{0,00000059}
$$
$$
f_{C,IN}=1 693 933,46797821 \ \mathrm{Hz} \approx 1,69393347 \ \mathrm{MHz}
$$ 
##### 4.6.5.3 Nyquist Frequency Attenuation

The capacitive attenuation is
normalized to the resistive
midband transfer characteristic.

$$
A_{IN,N}=
\frac{1}
{\sqrt{1+\left(\frac{f_N}{f_{C,IN}}\right)^2}}
$$
$$
A_{IN,N}=
\frac{1}
{\sqrt{1+\left(\frac{13020}{1 693 933,46797821}\right)^2}}
$$
$$
A_{IN,N}=
\frac{1}
{1,00002954}
$$
$$
A_{IN,N}=0,99997046
$$

$$
L_{IN,N}=20\log_{10}(A_{IN,N})
$$
$$
L_{IN,N}=-0,00025658 \ \mathrm{dB}
$$

The total modeled insertion loss is:

$$
L_{IN,TOTAL}=L_{IN,0}+L_{IN,N}
$$
$$
L_{IN,TOTAL}=(-0,00408141) + (-0,00025658)
$$
$$
L_{IN,TOTAL}=-0,00433799 \ \mathrm{dB}
$$

#### 4.6.6 Complete Input Interface Loading

The complete input interface includes
the selected input termination resistor,
the protection resistor and the
effective buffer input impedance.

##### 4.6.6.1 Effective LINE Input Resistance

$$
R_{IN,LINE}=
R_1\parallel(R_3+R_{IN,BUF})
$$
$$
R_{IN,LINE}=
\frac{R_1(R_3+R_{IN,BUF})}
{R_1+R_3+R_{IN,BUF}}
$$
$$
R_{IN,LINE}=
\frac{12000(4700+9 999 990,00001)}
{12000+4700+9 999 990,00001}
$$
$$
R_{IN,LINE}=
\frac{120 056 280 000,12}
{10 016 690,00001}
$$
$$
R_{IN,LINE}=11 985,62399355 \Omega
$$

##### 4.6.6.2 Effective HI-Z Input Resistance

$$
R_{IN,HIZ}=
R_2\parallel(R_3+R_{IN,BUF})
$$

$$
R_{IN,HIZ}=
\frac{R_2(R_3+R_{IN,BUF})}
{R_2+R_3+R_{IN,BUF}}
$$
$$
R_{IN,HIZ}=
\frac{100000(4700+9 999 990,00001)}
{100000+4700+9 999 990,00001}
$$
$$
R_{IN,HIZ}=
\frac{1 000 469 000 001}
{10 104 690,00001}
$$
$$
R_{IN,HIZ}=99 010,36053555 \Omega
$$

These results represent the
resistive approximation of the
input network after the selected
coupling capacitor.

##### 4.6.6.3 Revised High-Pass Cutoff Frequencies

For a zero-impedance signal source:

$$
f_{HP,LINE}=
\frac{1}{2\pi R_{IN,LINE}C_1}
$$
$$
f_{HP,LINE}=
\frac{1}{2\pi \cdot 11 985,62399355 \cdot 0.000001}
$$
$$
f_{HP,LINE}=
\frac{1}{0,0753079}
$$
$$
f_{HP,LINE}=13,27881996 \ \mathrm {Hz}
$$


$$
f_{HP,HIZ}=
\frac{1}{2\pi R_{IN,HIZ}C_2}
$$
$$
f_{HP,HIZ}=
\frac{1}{2\pi \cdot 99 010,36053555 \cdot 0.00000012 }
$$
$$
f_{HP,HIZ}=
\frac{1}{0,07465205}
$$
$$
f_{HP,HIZ}=13,39547887 \ \mathrm{Hz}
$$

The parasitic input capacitances
are neglected near the calculated
high-pass cutoff frequencies.

##### 4.6.6.4 Complete Complex Input Impedance

$$
Z_{NODE}(f)=
\frac{1}
{\frac{1}{R_{IN,BUF}}+
j2\pi fC_{IN,TOTAL}}
$$

$$
Z_{RCA}(f)=
\frac{1}{j2\pi fC_k}
+
\left[
R_k\parallel(R_3+Z_{NODE}(f))
\right]
$$

Where:

- k = 1 for LINE mode
- k = 2 for HI-Z mode
- j is the imaginary unit

The model excludes:

- Finite frequency-dependent loop gain
- Voltage-dependent diode capacitance
- Diode leakage conductance
- PCB parasitic capacitance
- Coupling capacitor leakage
- Component tolerances
- Supply rail impedance
- Nonlinear input behaviour

The actual input impedance and
frequency response require
experimental verification.

Final component approval remains
pending.

Protected input node - Impedance magnitude:
![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system%2C%20%26quot%3Bsystem-ui%26quot%3B%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20sans-serif%22%20font-weight%3D%22430%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb\(26%2C%2028%2C%2031\)%22%20viewBox%3D%220%200%20350%20240%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Cline%20x1%3D%2252%22%20x2%3D%22330%22%20y1%3D%22195%22%20y2%3D%22195%22%20stroke%3D%22currentColor%22%20opacity%3D%22.13%22%2F%3E%3Ctext%20x%3D%2244%22%20y%3D%22199%22%20text-anchor%3D%22end%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3E10%20k%CE%A9%3C%2Ftext%3E%3Cline%20x1%3D%2252%22%20x2%3D%22330%22%20y1%3D%22140%22%20y2%3D%22140%22%20stroke%3D%22currentColor%22%20opacity%3D%22.13%22%2F%3E%3Ctext%20x%3D%2244%22%20y%3D%22144%22%20text-anchor%3D%22end%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3E100%20k%CE%A9%3C%2Ftext%3E%3Cline%20x1%3D%2252%22%20x2%3D%22330%22%20y1%3D%2285%22%20y2%3D%2285%22%20stroke%3D%22currentColor%22%20opacity%3D%22.13%22%2F%3E%3Ctext%20x%3D%2244%22%20y%3D%2289%22%20text-anchor%3D%22end%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3E1%20M%CE%A9%3C%2Ftext%3E%3Cline%20x1%3D%2252%22%20x2%3D%22330%22%20y1%3D%2230%22%20y2%3D%2230%22%20stroke%3D%22currentColor%22%20opacity%3D%22.13%22%2F%3E%3Ctext%20x%3D%2244%22%20y%3D%2234%22%20text-anchor%3D%22end%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3E10%20M%CE%A9%3C%2Ftext%3E%3Cline%20x1%3D%2252%22%20x2%3D%2252%22%20y1%3D%2230%22%20y2%3D%22195%22%20stroke%3D%22currentColor%22%20opacity%3D%22.08%22%2F%3E%3Ctext%20x%3D%2252%22%20y%3D%22211%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20font-size%3D%2210%22%3E10%3C%2Ftext%3E%3Cline%20x1%3D%22121.5%22%20x2%3D%22121.5%22%20y1%3D%2230%22%20y2%3D%22195%22%20stroke%3D%22currentColor%22%20opacity%3D%22.08%22%2F%3E%3Ctext%20x%3D%22121.5%22%20y%3D%22211%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20font-size%3D%2210%22%3E100%3C%2Ftext%3E%3Cline%20x1%3D%22191%22%20x2%3D%22191%22%20y1%3D%2230%22%20y2%3D%22195%22%20stroke%3D%22currentColor%22%20opacity%3D%22.08%22%2F%3E%3Ctext%20x%3D%22191%22%20y%3D%22211%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20font-size%3D%2210%22%3E1k%3C%2Ftext%3E%3Cline%20x1%3D%22260.5%22%20x2%3D%22260.5%22%20y1%3D%2230%22%20y2%3D%22195%22%20stroke%3D%22currentColor%22%20opacity%3D%22.08%22%2F%3E%3Ctext%20x%3D%22260.5%22%20y%3D%22211%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20font-size%3D%2210%22%3E10k%3C%2Ftext%3E%3Cline%20x1%3D%22330%22%20x2%3D%22330%22%20y1%3D%2230%22%20y2%3D%22195%22%20stroke%3D%22currentColor%22%20opacity%3D%22.08%22%2F%3E%3Ctext%20x%3D%22330%22%20y%3D%22211%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20font-size%3D%2210%22%3E100k%3C%2Ftext%3E%3Cpath%20d%3D%22M52%2030.000193622702227%20L53.7375%2030.00021433352464%20L55.475%2030.000237571406814%20L57.2125%2030.000263644685617%20L58.95%2030.000292899317827%20L60.6875%2030.000325723469786%20L62.425%2030.00036255266656%20L64.1625%2030.000403875569845%20L65.9%2030.000450240459713%20L67.6375%2030.000502262507496%20L69.375%2030.000560631935343%20L71.1125%2030.000626123170974%20L72.85%2030.000699605118427%20L74.5875%2030.00078205268133%20L76.325%2030.00087455969077%20L78.0625%2030.00097835340958%20L79.8%2030.001094810803664%20L81.5375%2030.001225476797117%20L83.275%2030.001372084751267%20L85.01249999999999%2030.00153657943889%20L86.75%2030.00172114281696%20L88.48750000000001%2030.00192822293775%20L90.225%2030.002160566380468%20L91.9625%2030.002421254630008%20L93.69999999999999%2030.00271374488304%20L95.4375%2030.00304191581725%20L97.17500000000001%2030.003410118926922%20L98.9125%2030.00382323609759%20L100.65%2030.004286744175744%20L102.38749999999999%2030.004806787379124%20L104.125%2030.00539025849403%20L105.86250000000001%2030.00604488991985%20L107.6%2030.006779355746346%20L109.3375%2030.007603386190738%20L111.07499999999999%2030.008527895876824%20L112.8125%2030.009565127615815%20L114.55000000000001%2030.01072881353909%20L116.28750000000001%2030.012034355653014%20L118.02499999999999%2030.01349902812143%20L119.7625%2030.015142203851667%20L121.5%2030.016985608249712%20L123.2375%2030.019053603337596%20L124.97500000000001%2030.021373505783288%20L126.71249999999999%2030.02397594278702%20L128.45%2030.026895250198862%20L130.1875%2030.03016991771628%20L131.925%2030.033843086520562%20L133.66250000000002%2030.037963105270677%20L135.39999999999998%2030.042584150970555%20L137.1375%2030.047766921869908%20L138.875%2030.053579410239507%20L140.6125%2030.060097763581552%20L142.35000000000002%2030.06740724358167%20L144.08749999999998%2030.075603292874575%20L145.825%2030.08479272046273%20L147.5625%2030.095095017376707%20L149.3%2030.1066438148693%20L151.03750000000002%2030.119588498053986%20L152.77499999999998%2030.134095988387628%20L154.5125%2030.150352708690633%20L156.25%2030.168566744420332%20L157.9875%2030.18897021457053%20L159.72500000000002%2030.21182186473399%20L161.46249999999998%2030.23740989339899%20L163.2%2030.266055020273313%20L164.9375%2030.29811380213522%20L166.675%2030.333982197156217%20L168.41250000000002%2030.37409937255154%20L170.14999999999998%2030.41895174247537%20L171.8875%2030.46907721296205%20L173.625%2030.525069598062345%20L175.3625%2030.587583155798512%20L177.10000000000002%2030.65733717385322%20L178.83749999999998%2030.73512051278007%20L180.57500000000002%2030.821795988892347%20L182.3125%2030.91830444996043%20L184.04999999999998%2031.02566836485724%20L185.7875%2031.14499471416707%20L187.525%2031.277476933892956%20L189.26250000000002%2031.424395630785995%20L191%2031.587117758265777%20L192.73749999999998%2031.76709392000319%20L194.475%2031.96585345839813%20L196.2125%2032.18499699244896%20L197.95000000000002%2032.42618609928513%20L199.6875%2032.69112989115584%20L201.42499999999998%2032.98156832928814%20L203.1625%2033.29925224030285%20L204.9%2033.64592015949174%20L206.63750000000002%2034.02327231402771%20L208.375%2034.43294226922137%20L210.11249999999998%2034.8764669783626%20L211.85%2035.35525618301196%20L213.5875%2035.8705622840983%20L215.32500000000002%2036.42345192215848%20L217.0625%2037.01478054700857%20L218.79999999999998%2037.64517120814756%20L220.5375%2038.31499865115745%20L222.275%2039.02437956712657%20L224.01250000000002%2039.77316952806899%20L225.75%2040.56096677795861%20L227.48749999999998%2041.38712266969952%20L229.225%2042.250758178744235%20L230.9625%2043.15078561698738%20L232.70000000000002%2044.08593444155707%20L234.4375%2045.05477991739312%20L236.17499999999998%2046.05577335366252%20L237.9125%2047.08727268494499%20L239.65%2048.14757229305303%20L241.38750000000002%2049.23493114342324%20L243.125%2050.347598518515525%20L244.86249999999998%2051.48383684810253%20L246.6%2052.641941344682806%20L248.3375%2053.82025633814288%20L250.07500000000002%2055.0171883588778%20L251.8125%2056.231216139120136%20L253.54999999999998%2057.46089778826996%20L255.2875%2058.70487545235696%20L257.025%2059.96187779488477%20L258.76250000000005%2061.2307206414994%20L260.5%2062.51030611956915%20L262.23749999999995%2063.79962060085478%20L263.975%2065.09773172530558%20L265.7125%2066.4037847501528%20L267.45000000000005%2067.7169984335854%20L269.1875%2069.03666062834546%20L270.92499999999995%2070.36212372886922%20L272.6625%2071.6928000869242%20L274.4%2073.02815748543179%20L276.13750000000005%2074.36771473841009%20L277.875%2075.71103746661322%20L279.61249999999995%2077.0577340832403%20L281.35%2078.40745201172271%20L283.0875%2079.7598741477285%20L284.82500000000005%2081.11471556979828%20L286.5625%2082.47172049711531%20L288.29999999999995%2083.83065948850363%20L290.0375%2085.19132687357379%20L291.775%2086.55353840475549%20L293.51250000000005%2087.917129117561%20L295.25%2089.28195138565226%20L296.98749999999995%2090.64787315698027%20L298.725%2092.0147763573243%20L300.4625%2093.38255544787579%20L302.20000000000005%2094.75111612401518%20L303.9375%2096.12037414306307%20L305.67499999999995%2097.4902542694937%20L307.4125%2098.86068932685372%20L309.15000000000003%20100.23161934639549%20L310.8875%20101.60299080319886%20L312.625%20102.97475593129974%20L314.3625%20104.34687211005746%20L316.09999999999997%20105.71930131467253%20L317.83750000000003%20107.09200962440383%20L319.575%20108.46496678262857%20L321.3125%20109.83814580344252%20L323.05%20111.21152262000355%20L324.78749999999997%20112.5850757702925%20L326.52500000000003%20113.95878611639033%20L328.2625%20115.33263659376068%20L330%20116.70661198738283%22%20stroke%3D%22%23648de5%22%20stroke-width%3D%222.3%22%20fill%3D%22none%22%2F%3E%3Cpath%20d%3D%22M52%2030.00190971199916%20L53.7375%2030.00213979716787%20L55.475%2030.002397951696366%20L57.2125%2030.00268759919865%20L58.95%2030.00301258067904%20L60.6875%2030.00337720537027%20L62.425%2030.00378630775083%20L64.1625%2030.00424531148937%20L65.9%2030.00476030115479%20L67.6375%2030.005338102628173%20L69.375%2030.005986373267802%20L71.1125%2030.006713703000884%20L72.85%2030.00752972765636%20L74.5875%2030.0084452560082%20L76.325%2030.009472412171533%20L78.0625%2030.010624795186033%20L79.8%2030.011917657836648%20L81.5375%2030.01336810699678%20L83.275%2030.014995328044762%20L85.01249999999999%2030.01682083619474%20L86.75%2030.018868757905267%20L88.48750000000001%2030.021166145884393%20L90.225%2030.023743331599945%20L91.9625%2030.02663431963319%20L93.69999999999999%2030.02987722868022%20L95.4375%2030.03351478451779%20L97.17500000000001%2030.037594870801172%20L98.9125%2030.042171144158118%20L100.65%2030.047303720683004%20L102.38749999999999%2030.05305994161293%20L104.125%2030.059515226683374%20L105.86250000000001%2030.066754024406606%20L107.6%2030.07487086927935%20L109.3375%2030.083971556694024%20L111.07499999999999%2030.094174447080377%20L112.8125%2030.105611911511744%20L114.55000000000001%2030.118431931640345%20L116.28750000000001%2030.13279986732391%20L118.02499999999999%2030.148900405622953%20L119.7625%2030.166939704895725%20L121.5%2030.187147747408034%20L123.2375%2030.209780913090157%20L124.97500000000001%2030.2351247856638%20L126.71249999999999%2030.263497200162504%20L128.45%2030.2952515376696%20L130.1875%2030.330780268661158%20L131.925%2030.370518740392384%20L133.66250000000002%2030.414949195999895%20L135.39999999999998%2030.464605003070233%20L137.1375%2030.52007505700658%20L138.875%2030.582008309253126%20L140.6125%2030.651118352010087%20L142.35000000000002%2030.728187969240423%20L144.08749999999998%2030.814073538434855%20L145.825%2030.90970913885272%20L147.5625%2031.01611019018904%20L149.3%2031.13437641163253%20L151.03750000000002%2031.265693856392346%20L152.77499999999998%2031.41133574295722%20L154.5125%2031.57266177432058%20L156.25%2031.751115613702325%20L157.9875%2031.948220174242465%20L159.72500000000002%2032.165570385750186%20L161.46249999999998%2032.40482312924786%20L163.2%2032.66768408502449%20L164.9375%2032.95589132668505%20L166.675%2033.27119561497577%20L168.41250000000002%2033.615337500973055%20L170.14999999999998%2033.99002153470485%20L171.8875%2034.39688808398188%20L173.625%2034.837483485672976%20L175.3625%2035.31322945973838%20L177.10000000000002%2035.82539289349717%20L178.83749999999998%2036.37505722714829%20L180.57500000000002%2036.9630967206447%20L182.3125%2037.59015484113198%20L184.04999999999998%2038.25662787233205%20L185.7875%2038.962654616361135%20L187.525%2039.70811274994827%20L189.26250000000002%2040.49262203661735%20L191%2041.31555421707111%20L192.73749999999998%2042.176049037384985%20L194.475%2043.07303556195751%20L196.2125%2044.0052576817871%20L197.95000000000002%2044.971302584691074%20L199.6875%2045.96963090716517%20L201.42499999999998%2046.99860733135813%20L203.1625%2048.05653051004708%20L204.9%2049.14166137694119%20L206.63750000000002%2050.25224910642879%20L208.375%2051.386554204329514%20L210.11249999999998%2052.54286842092304%20L211.85%2053.71953136571966%20L213.5875%2054.9149438613407%20L215.32500000000002%2056.127578197390505%20L217.0625%2057.35598553409807%20L218.79999999999998%2058.59880076237519%20L220.5375%2059.85474515616835%20L222.275%2061.12262715982217%20L224.01250000000002%2062.40134164301992%20L225.75%2063.689867933759956%20L227.48749999999998%2064.98726691014977%20L229.225%2066.29267739813386%20L230.9625%2067.60531208738915%20L232.70000000000002%2068.9244531435304%20L234.4375%2070.24944766283477%20L236.17499999999998%2071.5797030867391%20L237.9125%2072.91468266780545%20L239.65%2074.25390105680222%20L241.38750000000002%2075.59692006190753%20L243.125%2076.94334461558367%20L244.86249999999998%2078.29281897207773%20L246.6%2079.64502314843735%20L248.3375%2080.99966961403643%20L250.07500000000002%2082.35650022755215%20L251.8125%2083.71528341581018%20L253.54999999999998%2085.07581158564514%20L255.2875%2086.43789875766711%20L257.025%2087.8013784093709%20L258.76250000000005%2089.16610151420512%20L260.5%2090.53193476288203%20L262.23749999999995%2091.89875895323658%20L263.975%2093.26646753524666%20L265.7125%2094.6349652983141%20L267.45000000000005%2096.00416718852888%20L269.1875%2097.3739972443452%20L270.92499999999995%2098.74438763984399%20L272.6625%20100.11527782552949%20L274.4%20101.48661375736712%20L276.13750000000005%20102.85834720551935%20L277.875%20104.23043513495335%20L279.61249999999995%20105.60283915077432%20L281.35%20106.9755250017824%20L283.0875%20108.34846213634765%20L284.82500000000005%20109.72162330525339%20L286.5625%20111.09498420667302%20L288.29999999999995%20112.46852316891287%20L290.0375%20113.84222086698657%20L291.775%20115.21606006947991%20L293.51250000000005%20116.59002541251884%20L295.25%20117.96410319798247%20L296.98749999999995%20119.33828121339164%20L298.725%20120.71254857117155%20L300.4625%20122.08689556522555%20L302.20000000000005%20123.46131354297101%20L303.9375%20124.83579479118505%20L305.67499999999995%20126.21033243417854%20L307.4125%20127.58492034297672%20L309.15000000000003%20128.9595530543225%20L310.8875%20130.33422569844504%20L312.625%20131.70893393464982%20L314.3625%20133.08367389388644%20L316.09999999999997%20134.4584421275401%20L317.83750000000003%20135.833235561776%20L319.575%20137.20805145683377%20L321.3125%20138.58288737073943%20L323.05%20139.95774112695395%20L324.78749999999997%20141.33261078553363%20L326.52500000000003%20142.7074946174217%20L328.2625%20144.08239108153057%20L330%20145.4572988043141%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.3%22%20fill%3D%22none%22%2F%3E%3Ccircle%20cx%3D%2272.9215846986467%22%20cy%3D%2230.00756540700897%22%20r%3D%224%22%20fill%3D%22%23E99138%22%2F%3E%3Ctext%20x%3D%2279.9215846986467%22%20y%3D%2221.00756540700897%22%20font-size%3D%2210%22%20fill%3D%22%23E99138%22%3E9.997%20M%CE%A9%3C%2Ftext%3E%3Ccircle%20cx%3D%22191%22%20cy%3D%2241.31555421212505%22%20r%3D%224%22%20fill%3D%22%23E99138%22%2F%3E%3Ctext%20x%3D%22197%22%20y%3D%2259.31555421212505%22%20font-size%3D%2210%22%20fill%3D%22%23E99138%22%3E6.227%20M%CE%A9%3C%2Ftext%3E%3Ccircle%20cx%3D%22268.465463404136%22%20cy%3D%2296.804678090136%22%20r%3D%224%22%20fill%3D%22%23E99138%22%2F%3E%3Ctext%20x%3D%22276.465463404136%22%20y%3D%22111.804678090136%22%20font-size%3D%2210%22%20fill%3D%22%23E99138%22%3E610%20k%CE%A9%3C%2Ftext%3E%3Cline%20x1%3D%22268.465463404136%22%20x2%3D%22268.465463404136%22%20y1%3D%2230%22%20y2%3D%22195%22%20stroke%3D%22currentColor%22%20stroke-dasharray%3D%224%203%22%20opacity%3D%22.5%22%2F%3E%3Ctext%20x%3D%22268.465463404136%22%20y%3D%2220%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20font-size%3D%2210%22%3ENyquist%3C%2Ftext%3E%3Ctext%20x%3D%22190%22%20y%3D%22233%22%20text-anchor%3D%22middle%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%3EFrequency%20\(Hz\)%3C%2Ftext%3E%3C%2Fsvg%3E)

Frequency response - R3 + Buffer Input network:
![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system%2C%20%26quot%3Bsystem-ui%26quot%3B%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20sans-serif%22%20font-weight%3D%22430%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb\(26%2C%2028%2C%2031\)%22%20viewBox%3D%220%200%20350%20215%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Cline%20x1%3D%2244%22%20x2%3D%22330%22%20y1%3D%2230%22%20y2%3D%2230%22%20stroke%3D%22currentColor%22%20opacity%3D%22.13%22%2F%3E%3Ctext%20x%3D%2236%22%20y%3D%2234%22%20fill%3D%22currentColor%22%20text-anchor%3D%22end%22%20font-size%3D%2210%22%3E0%3C%2Ftext%3E%3Cline%20x1%3D%2244%22%20x2%3D%22330%22%20y1%3D%2267.5%22%20y2%3D%2267.5%22%20stroke%3D%22currentColor%22%20opacity%3D%22.13%22%2F%3E%3Ctext%20x%3D%2236%22%20y%3D%2271.5%22%20fill%3D%22currentColor%22%20text-anchor%3D%22end%22%20font-size%3D%2210%22%3E-5%3C%2Ftext%3E%3Cline%20x1%3D%2244%22%20x2%3D%22330%22%20y1%3D%22105%22%20y2%3D%22105%22%20stroke%3D%22currentColor%22%20opacity%3D%22.13%22%2F%3E%3Ctext%20x%3D%2236%22%20y%3D%22109%22%20fill%3D%22currentColor%22%20text-anchor%3D%22end%22%20font-size%3D%2210%22%3E-10%3C%2Ftext%3E%3Cline%20x1%3D%2244%22%20x2%3D%22330%22%20y1%3D%22142.5%22%20y2%3D%22142.5%22%20stroke%3D%22currentColor%22%20opacity%3D%22.13%22%2F%3E%3Ctext%20x%3D%2236%22%20y%3D%22146.5%22%20fill%3D%22currentColor%22%20text-anchor%3D%22end%22%20font-size%3D%2210%22%3E-15%3C%2Ftext%3E%3Cline%20x1%3D%2244%22%20x2%3D%22330%22%20y1%3D%22180%22%20y2%3D%22180%22%20stroke%3D%22currentColor%22%20opacity%3D%22.13%22%2F%3E%3Ctext%20x%3D%2236%22%20y%3D%22184%22%20fill%3D%22currentColor%22%20text-anchor%3D%22end%22%20font-size%3D%2210%22%3E-20%3C%2Ftext%3E%3Cline%20x1%3D%2244%22%20x2%3D%2244%22%20y1%3D%2230%22%20y2%3D%22180%22%20stroke%3D%22currentColor%22%20opacity%3D%22.08%22%2F%3E%3Ctext%20x%3D%2244%22%20y%3D%22196%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3E100%3C%2Ftext%3E%3Cline%20x1%3D%22101.2%22%20x2%3D%22101.2%22%20y1%3D%2230%22%20y2%3D%22180%22%20stroke%3D%22currentColor%22%20opacity%3D%22.08%22%2F%3E%3Ctext%20x%3D%22101.2%22%20y%3D%22196%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3E1k%3C%2Ftext%3E%3Cline%20x1%3D%22158.4%22%20x2%3D%22158.4%22%20y1%3D%2230%22%20y2%3D%22180%22%20stroke%3D%22currentColor%22%20opacity%3D%22.08%22%2F%3E%3Ctext%20x%3D%22158.4%22%20y%3D%22196%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3E10k%3C%2Ftext%3E%3Cline%20x1%3D%22215.60000000000002%22%20x2%3D%22215.60000000000002%22%20y1%3D%2230%22%20y2%3D%22180%22%20stroke%3D%22currentColor%22%20opacity%3D%22.08%22%2F%3E%3Ctext%20x%3D%22215.60000000000002%22%20y%3D%22196%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3E100k%3C%2Ftext%3E%3Cline%20x1%3D%22272.8%22%20x2%3D%22272.8%22%20y1%3D%2230%22%20y2%3D%22180%22%20stroke%3D%22currentColor%22%20opacity%3D%22.08%22%2F%3E%3Ctext%20x%3D%22272.8%22%20y%3D%22196%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3E1M%3C%2Ftext%3E%3Cline%20x1%3D%22330%22%20x2%3D%22330%22%20y1%3D%2230%22%20y2%3D%22180%22%20stroke%3D%22currentColor%22%20opacity%3D%22.08%22%2F%3E%3Ctext%20x%3D%22330%22%20y%3D%22196%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3E10M%3C%2Ftext%3E%3Cpath%20d%3D%22M44%2030.0306107110149%20L45.43%2030.030610724865813%20L46.86%2030.030610740406793%20L48.29%2030.030610757844062%20L49.72%2030.03061077740899%20L51.15%2030.03061079936121%20L52.58%2030.030610823992003%20L54.010000000000005%2030.030610851628207%20L55.44%2030.030610882636537%20L56.87%2030.030610917428458%20L58.3%2030.030610956465637%20L59.730000000000004%2030.03061100026607%20L61.16%2030.03061104941096%20L62.59%2030.030611104552435%20L64.02000000000001%2030.03061116642219%20L65.45%2030.030611235841196%20L66.88%2030.030611313730603%20L68.31%2030.030611401123952%20L69.74%2030.0306114991809%20L71.17%2030.03061160920261%20L72.6%2030.030611732649%20L74.03%2030.030611871158122%20L75.46000000000001%2030.030612026567916%20L76.89%2030.03061220094057%20L78.32%2030.0306123965899%20L79.75%2030.03061261611206%20L81.18%2030.03061286241998%20L82.61%2030.030613138782005%20L84.04%2030.030613448865292%20L85.47%2030.030613796784458%20L86.9%2030.03061418715618%20L88.33%2030.030614625160453%20L89.75999999999999%2030.03061511660932%20L91.19%2030.030615668024005%20L92.62%2030.03061628672146%20L94.05%2030.0306169809114%20L95.47999999999999%2030.030617759805306%20L96.91%2030.03061863373862%20L98.34%2030.0306196143079%20L99.77000000000001%2030.030620714524694%20L101.2%2030.03062194898819%20L102.63%2030.030623334078957%20L104.06%2030.030624888176302%20L105.49000000000001%2030.030626631902102%20L106.92%2030.030628588394517%20L108.35000000000001%2030.030630783614978%20L109.78%2030.030633246692673%20L111.21%2030.030636010311078%20L112.64%2030.03063911114165%20L114.07%2030.03064259033042%20L115.5%2030.030646494043985%20L116.93%2030.03065087408209%20L118.36%2030.03065578856497%20L119.79%2030.030661302704576%20L121.22%2030.030667489669856%20L122.65%2030.030674431557685%20L124.08000000000001%2030.030682220482174%20L125.50999999999999%2030.030690959796967%20L126.94%2030.03070076546666%20L128.37%2030.030711767605485%20L129.8%2030.030724112203867%20L131.23000000000002%2030.030737963065494%20L132.66%2030.03075350398084%20L134.09%2030.030770941165823%20L135.51999999999998%2030.03079050599805%20L136.95%2030.030812458086878%20L138.38%2030.03083708871803%20L139.81%2030.030864724718562%20L141.24%2030.030895732793248%20L142.67%2030.03093052439013%20L144.1%2030.030969561159647%20L145.53%2030.031013361079747%20L146.95999999999998%2030.031062505328283%20L148.39%2030.031117645993792%20L149.82%2030.031179514726944%20L151.25%2030.031248932447394%20L152.68%2030.031326820234664%20L154.11%2030.031414211547624%20L155.54000000000002%2030.03151226593438%20L156.97%2030.031622284414446%20L158.4%2030.031745726737%20L159.83%2030.031884230744023%20L161.26%2030.032039634094765%20L162.69%2030.03221399863951%20L164.12%2030.03240963776529%20L165.55%2030.032629147075923%20L166.98000000000002%2030.032875438812276%20L168.41%2030.033151780468586%20L169.84%2030.033461838115635%20L171.26999999999998%2030.033809725003913%20L172.70000000000002%2030.034200056089283%20L174.13%2030.034638009201913%20L175.56%2030.035129393666328%20L176.99%2030.035680727278667%20L178.42%2030.036299322656685%20L179.85%2030.036993384101073%20L181.28%2030.03777211624415%20L182.71%2030.038645845916122%20L184.14%2030.03962615883144%20L185.57%2030.04072605289064%20L187%2030.041960110108874%20L188.43%2030.043344689423556%20L189.86%2030.04489814290298%20L191.29%2030.046641058179038%20L192.72%2030.048596530263108%20L194.15%2030.050790466279334%20L195.58%2030.053251927067365%20L197.01000000000002%2030.05601351007246%20L198.44%2030.059111778458917%20L199.87%2030.062587741958918%20L201.3%2030.0664873956085%20L202.73000000000002%2030.07086232323156%20L204.16000000000003%2030.07577037331798%20L205.58999999999997%2030.08127641580964%20L207.01999999999998%2030.087453189264938%20L208.45%2030.09438224892502%20L209.88%2030.102155027360116%20L211.31%2030.110874020637386%20L212.73999999999998%2030.120654114327827%20L214.17%2030.13162406516302%20L215.6%2030.1439281557633%20L217.03%2030.157728041587042%20L218.46%2030.173204811089963%20L219.89%2030.19056128202303%20L221.32%2030.210024558820542%20L222.75%2030.231848878108593%20L224.18%2030.256318771459938%20L225.61%2030.283752576581506%20L227.04%2030.31450633007164%20L228.47%2030.348978076631255%20L229.9%2030.387612631030937%20L231.33%2030.43090683006535%20L232.76000000000002%2030.479415311963997%20L234.19%2030.533756860021043%20L235.62%2030.59462134524248%20L237.05%2030.662777299205334%20L238.48000000000002%2030.739080142618647%20L239.91000000000003%2030.82448108672352%20L241.33999999999997%2030.92003671302721%20L242.76999999999998%2031.026919221199083%20L244.2%2031.146427314437684%20L245.63%2031.279997665344084%20L247.06%2031.42921687236013%20L248.48999999999998%2031.59583377620069%20L249.92%2031.78177195655831%20L251.35%2031.98914217100189%20L252.78%2032.22025443007791%20L254.21%2032.47762932533601%20L255.64%2032.76400814129457%20L257.07%2033.0823611902579%20L258.5%2033.43589371380664%20L259.93%2033.828048601835114%20L261.36%2034.26250509635611%20L262.78999999999996%2034.743172582284984%20L264.22%2035.274178532613135%20L265.65%2035.85984968424189%20L267.08000000000004%2036.50468558789159%20L268.51%2037.21332381545689%20L269.94%2037.99049633351881%20L271.37%2038.840976870658224%20L272.8%2039.76951951977547%20L274.23%2040.78078931580049%20L275.66%2041.87928609256731%20L277.09%2043.06926351518148%20L278.52%2044.35464575792835%20L279.95%2045.73894479479473%20L281.38%2047.22518162805562%20L282.81%2048.81581494215746%20L284.24%2050.51268059067569%20L285.66999999999996%2052.316944981136984%20L287.1%2054.22907482266613%20L288.53%2056.24882488298054%20L289.96000000000004%2058.37524443132912%20L291.39%2060.6067020105831%20L292.82%2062.94092718184845%20L294.25%2065.37506701093366%20L295.68%2067.9057543924708%20L297.11%2070.52918488225163%20L298.53999999999996%2073.24119854787361%20L299.97%2076.03736343827981%20L301.40000000000003%2078.91305757565988%20L302.83%2081.86354683361743%20L304.26%2084.88405662186271%20L305.69%2087.96983589006888%20L307.12%2091.11621254041006%20L308.55%2094.31863986042437%20L309.98%2097.57273402959623%20L311.41%20100.87430310179319%20L312.84%20104.21936811960049%20L314.27%20107.60417718197127%20L315.7%20111.02521337494488%20L317.13%20114.47919750061351%20L318.56%20117.96308651681461%20L319.99%20121.47406854309182%20L321.42%20125.00955520951497%20L322.84999999999997%20128.5671720340369%20L324.28%20132.14474741899497%20L325.71%20135.74030076389704%20L327.14%20139.35203010365314%20L328.57%20142.97829960135329%20L330%20146.61762715381514%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.5%22%20fill%3D%22none%22%2F%3E%3Cline%20x1%3D%22164.9557482980803%22%20x2%3D%22164.9557482980803%22%20y1%3D%2230%22%20y2%3D%22180%22%20stroke%3D%22%23648de5%22%20stroke-dasharray%3D%224%203%22%20opacity%3D%22.7%22%2F%3E%3Ccircle%20cx%3D%22164.9557482980803%22%20cy%3D%2230.03253485%22%20r%3D%224%22%20fill%3D%22%23648de5%22%2F%3E%3Ctext%20x%3D%22164.9557482980803%22%20y%3D%2220%22%20text-anchor%3D%22middle%22%20fill%3D%22%23648de5%22%20font-size%3D%2210%22%3ENyquist%3C%2Ftext%3E%3Cline%20x1%3D%22285.89287114566076%22%20x2%3D%22285.89287114566076%22%20y1%3D%2230%22%20y2%3D%22180%22%20stroke%3D%22%23E99138%22%20stroke-dasharray%3D%224%203%22%20opacity%3D%22.7%22%2F%3E%3Ccircle%20cx%3D%22285.89287114566076%22%20cy%3D%2252.607860275%22%20r%3D%224%22%20fill%3D%22%23E99138%22%2F%3E%3Ctext%20x%3D%22285.89287114566076%22%20y%3D%2220%22%20text-anchor%3D%22middle%22%20fill%3D%22%23E99138%22%20font-size%3D%2210%22%3Efc%3C%2Ftext%3E%3Ctext%20x%3D%228%22%20y%3D%2214%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3EdB%3C%2Ftext%3E%3Ctext%20x%3D%22185%22%20y%3D%22213%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%3EFrequency%20\(Hz\)%3C%2Ftext%3E%3C%2Fsvg%3E)

#### 4.6.7 Engineering Evaluation

The effective DC input resistance of
the unity-gain buffer is dominated
by the bias return resistor R5.

$$
\boxed{R_{IN,BUF}\approx9.999990\ \mathrm{M\Omega}}
$$

The contribution of the intrinsic
common-mode input resistance results
in a relative resistance reduction
of approximately 1 ppm.

The combined input capacitance is
estimated using typical datasheet
reference values.

$$
\boxed{C_{IN,TOTAL}=20\ \mathrm{pF}}
$$

##### Frequency-Dependent Input Impedance

| Frequency | Impedance magnitude |
|---|---:|
| DC | 9.999990 MΩ |
| 20 Hz | 9.996833 MΩ |
| 1 kHz | 6.226768 MΩ |
| 13020 Hz | 610.055701 kΩ |

The input impedance decreases with
increasing frequency.

However, this does not directly
represent the attenuation of the
input signal.

##### Input Network Attenuation

The calculated Thévenin resistance
of the simplified input network is:

$$
\boxed{R_{TH,AC}=4697.792036\ \Omega}
$$

The parasitic low-pass cutoff
frequency is:

$$
\boxed{f_{C,IN}\approx1.693933\ \mathrm{MHz}}
$$

The resistive insertion loss is:

$$
\boxed{L_{IN,0}\approx-0.00408141\ \mathrm{dB}}
$$

The additional capacitive attenuation
at the Nyquist frequency is:

$$
\boxed{L_{IN,N}\approx-0.00025657\ \mathrm{dB}}
$$

The total modeled attenuation is:

$$
\boxed{L_{IN,TOTAL}\approx-0.00433798\ \mathrm{dB}}
$$

The relative amplitude loss is:

$$
K_{LOSS}=(1-A_{IN,0}A_{IN,N})\cdot100\%
$$

$$
\boxed{K_{LOSS}\approx0.04993\%}
$$

These results apply to the simplified
network driven by an ideal voltage
source at the node preceding R3.

##### Cross-Brick Input Interface Evaluation

| Parameter | LINE | HI-Z |
|---|---:|---:|
| Nominal resistance | 12 kΩ | 100 kΩ |
| Effective resistive load | 11.985624 kΩ | 99.010361 kΩ |
| Resistance reduction | 0.1198% | 0.9896% |
| High-pass cutoff | 13.278820 Hz | 13.395479 Hz |

The finite buffer input resistance
introduces a relatively small
change in the input termination
network.

The intended high-pass filter
characteristics established in
BRICK 001 are largely preserved
under the stated assumptions.

##### Engineering Assessment

The preliminary analysis indicates
that the selected 10 MΩ bias return
resistor introduces minimal
resistive loading.

The modeled parasitic capacitances
introduce negligible attenuation
at the intended Nyquist frequency.

However, the high resistance of R5
increases sensitivity to leakage
currents during switch transitions,
as established in BRICK 002 and
Section 4.5.

The final bias return resistor
selection must therefore account
for both input loading and leakage
current sensitivity.

The calculated results do not
include the complete frequency
response of the operational
amplifier or the actual signal
source impedance.

The capacitance values are typical
datasheet reference values and
do not represent guaranteed
worst-case limits.

PCB parasitics, component tolerances,
nonlinear junction capacitance
and finite loop gain require
further investigation.

Preliminary mathematical verification
completed.

Experimental verification and
final component approval remain
pending.

##### Datasheet Verification

- Texas Instruments OPAx134
  SBOS058B, November 2024,
  Section 5.7, page 7.
- Vishay BAT42/BAT43
  Document 85660, Revision 2.2,
  page 2, Figure 4.


### 4.7 Output Isolation Resistor
![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system%2C%20%26quot%3Bsystem-ui%26quot%3B%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20sans-serif%22%20font-weight%3D%22430%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb\(26%2C%2028%2C%2031\)%22%20viewBox%3D%220%200%20350%20220%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Cg%20fill%3D%22none%22%20stroke%3D%22currentColor%22%20stroke-width%3D%221.5%22%20stroke-linejoin%3D%22round%22%3E%3Cpath%20d%3D%22M10%2060%20H55%20M55%2035%20V125%20L145%2080%20Z%20M145%2080%20H188%20M238%2080%20H295%20V112%20M55%20100%20H32%20V155%20H161%20V80%22%2F%3E%3Crect%20x%3D%22188%22%20y%3D%2271%22%20width%3D%2250%22%20height%3D%2218%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222%22%2F%3E%3Crect%20x%3D%22287%22%20y%3D%22112%22%20width%3D%2216%22%20height%3D%2263%22%2F%3E%3Cpath%20d%3D%22M295%20175%20V195%20M282%20195%20H308%20M287%20201%20H303%20M292%20207%20H298%20M345%20144%20H307%20M315%20139%20L307%20144%20L315%20149%22%2F%3E%3Ccircle%20cx%3D%22161%22%20cy%3D%2280%22%20r%3D%223%22%20fill%3D%22currentColor%22%2F%3E%3Ccircle%20cx%3D%22295%22%20cy%3D%2280%22%20r%3D%223%22%20fill%3D%22currentColor%22%2F%3E%3C%2Fg%3E%3Cg%20fill%3D%22currentColor%22%20font-size%3D%2211%22%3E%3Ctext%20x%3D%2210%22%20y%3D%2246%22%3EVin%3C%2Ftext%3E%3Ctext%20x%3D%2263%22%20y%3D%2265%22%20font-size%3D%2216%22%3E%2B%3C%2Ftext%3E%3Ctext%20x%3D%2263%22%20y%3D%22106%22%20font-size%3D%2216%22%3E%E2%88%92%3C%2Ftext%3E%3Ctext%20x%3D%2298%22%20y%3D%2283%22%20text-anchor%3D%22middle%22%3EU1A%3C%2Ftext%3E%3Ctext%20x%3D%2298%22%20y%3D%2224%22%20text-anchor%3D%22middle%22%3EOPA2134%3C%2Ftext%3E%3Ctext%20x%3D%22161%22%20y%3D%2265%22%20text-anchor%3D%22middle%22%3EVA%3C%2Ftext%3E%3Ctext%20x%3D%22213%22%20y%3D%2245%22%20text-anchor%3D%22middle%22%20fill%3D%22%23E99138%22%20font-weight%3D%22bold%22%3ER4%3C%2Ftext%3E%3Ctext%20x%3D%22213%22%20y%3D%2259%22%20text-anchor%3D%22middle%22%20fill%3D%22%23E99138%22%3E100%20%CE%A9%3C%2Ftext%3E%3Ctext%20x%3D%22295%22%20y%3D%2265%22%20text-anchor%3D%22middle%22%3EVB%3C%2Ftext%3E%3Ctext%20x%3D%22278%22%20y%3D%22137%22%20text-anchor%3D%22end%22%3ERV1%3C%2Ftext%3E%3Ctext%20x%3D%22278%22%20y%3D%22151%22%20text-anchor%3D%22end%22%3E10%20k%CE%A9%20LOG%3C%2Ftext%3E%3Ctext%20x%3D%22342%22%20y%3D%22130%22%20text-anchor%3D%22end%22%20font-size%3D%229%22%3EVwiper%3C%2Ftext%3E%3Ctext%20x%3D%2295%22%20y%3D%22173%22%20text-anchor%3D%22middle%22%20fill%3D%22%23648de5%22%3ENegative%20feedback%3C%2Ftext%3E%3Ctext%20x%3D%22265%22%20y%3D%22216%22%20text-anchor%3D%22middle%22%3EGNDA%3C%2Ftext%3E%3C%2Fg%3E%3Crect%20x%3D%22178%22%20y%3D%2230%22%20width%3D%2270%22%20height%3D%2275%22%20rx%3D%225%22%20stroke%3D%22%23E99138%22%20stroke-dasharray%3D%224%203%22%20fill%3D%22%23E99138%22%20fill-opacity%3D%22.06%22%2F%3E%3C%2Fsvg%3E)

#### 4.7.1 Output Isolation Theory

The output isolation resistor R4
is located between the operational
amplifier output and the gain
control potentiometer.

Its intended functions include:

- Isolation from capacitive loading
- Reduction of load interaction
- Additional output current limitation

The resistor also introduces:

- Resistive insertion loss
- Additional output impedance
- Thermal noise
- Power dissipation

##### 4.7.1.1 Feedback Position
![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system%2C%20%26quot%3Bsystem-ui%26quot%3B%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20sans-serif%22%20font-weight%3D%22430%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb\(26%2C%2028%2C%2031\)%22%20viewBox%3D%220%200%20165%20130%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Cg%20stroke%3D%22currentColor%22%20stroke-width%3D%221.4%22%20fill%3D%22none%22%3E%3Cpath%20d%3D%22M5%2032%20H25%20M25%2017%20V77%20L79%2047%20Z%20M79%2047%20H96%20M126%2047%20H158%20M25%2062%20H13%20V100%20H86%20V47%22%2F%3E%3Crect%20x%3D%2296%22%20y%3D%2241%22%20width%3D%2230%22%20height%3D%2212%22%20stroke%3D%22%23E99138%22%2F%3E%3Ccircle%20cx%3D%2286%22%20cy%3D%2247%22%20r%3D%222.5%22%20fill%3D%22%23648de5%22%2F%3E%3C%2Fg%3E%3Cg%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3E%3Ctext%20x%3D%2229%22%20y%3D%2236%22%3E%2B%3C%2Ftext%3E%3Ctext%20x%3D%2229%22%20y%3D%2265%22%3E%E2%88%92%3C%2Ftext%3E%3Ctext%20x%3D%22111%22%20y%3D%2232%22%20fill%3D%22%23E99138%22%20text-anchor%3D%22middle%22%3ER4%3C%2Ftext%3E%3Ctext%20x%3D%22158%22%20y%3D%2239%22%20text-anchor%3D%22end%22%3EVout%3C%2Ftext%3E%3Ctext%20x%3D%2283%22%20y%3D%22120%22%20text-anchor%3D%22middle%22%20fill%3D%22%23648de5%22%3EFeedback%20before%20R4%3C%2Ftext%3E%3C%2Fg%3E%3C%2Fsvg%3E)
![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system%2C%20%26quot%3Bsystem-ui%26quot%3B%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20sans-serif%22%20font-weight%3D%22430%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb\(26%2C%2028%2C%2031\)%22%20viewBox%3D%220%200%20165%20130%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Cg%20stroke%3D%22currentColor%22%20stroke-width%3D%221.4%22%20fill%3D%22none%22%3E%3Cpath%20d%3D%22M5%2032%20H25%20M25%2017%20V77%20L79%2047%20Z%20M79%2047%20H96%20M126%2047%20H158%20M25%2062%20H13%20V100%20H142%20V47%22%2F%3E%3Crect%20x%3D%2296%22%20y%3D%2241%22%20width%3D%2230%22%20height%3D%2212%22%20stroke%3D%22%23E99138%22%2F%3E%3Ccircle%20cx%3D%22142%22%20cy%3D%2247%22%20r%3D%222.5%22%20fill%3D%22%23648de5%22%2F%3E%3C%2Fg%3E%3Cg%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3E%3Ctext%20x%3D%2229%22%20y%3D%2236%22%3E%2B%3C%2Ftext%3E%3Ctext%20x%3D%2229%22%20y%3D%2265%22%3E%E2%88%92%3C%2Ftext%3E%3Ctext%20x%3D%22111%22%20y%3D%2232%22%20fill%3D%22%23E99138%22%20text-anchor%3D%22middle%22%3ER4%3C%2Ftext%3E%3Ctext%20x%3D%22158%22%20y%3D%2239%22%20text-anchor%3D%22end%22%3EVout%3C%2Ftext%3E%3Ctext%20x%3D%2283%22%20y%3D%22120%22%20text-anchor%3D%22middle%22%20fill%3D%22%23648de5%22%3EFeedback%20after%20R4%3C%2Ftext%3E%3C%2Fg%3E%3C%2Fsvg%3E)

The isolation resistor is located
outside the negative feedback loop.

The voltage follower regulates the
operational amplifier output voltage
before the isolation resistor.

The voltage drop across R4 is not
compensated by the feedback loop.

Actual feedback-loop stability is
evaluated separately in Section 4.16.

#### 4.7.2 Resistive Voltage Divider Analysis
![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system%2C%20%26quot%3Bsystem-ui%26quot%3B%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20sans-serif%22%20font-weight%3D%22430%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb\(26%2C%2028%2C%2031\)%22%20viewBox%3D%220%200%20340%20190%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Cg%20stroke%3D%22currentColor%22%20stroke-width%3D%221.5%22%20fill%3D%22none%22%3E%3Cpath%20d%3D%22M15%2035%20H130%20M130%2035%20V50%20M130%2090%20V112%20M130%20157%20V169%20M130%20101%20H292%20M116%20169%20H144%20M121%20175%20H139%20M126%20181%20H134%22%2F%3E%3Crect%20x%3D%22122%22%20y%3D%2250%22%20width%3D%2216%22%20height%3D%2240%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222%22%2F%3E%3Crect%20x%3D%22122%22%20y%3D%22112%22%20width%3D%2216%22%20height%3D%2245%22%2F%3E%3Ccircle%20cx%3D%22130%22%20cy%3D%22101%22%20r%3D%223%22%20fill%3D%22currentColor%22%2F%3E%3Ccircle%20cx%3D%2215%22%20cy%3D%2235%22%20r%3D%223%22%2F%3E%3Ccircle%20cx%3D%22292%22%20cy%3D%22101%22%20r%3D%223%22%2F%3E%3Cpath%20d%3D%22M65%2045%20V85%20M60%2078%20L65%2085%20L70%2078%22%20stroke%3D%22%23648de5%22%2F%3E%3Cpath%20d%3D%22M178%2050%20V90%20M173%2057%20L178%2050%20L183%2057%20M173%2083%20L178%2090%20L183%2083%22%20stroke%3D%22%23E99138%22%2F%3E%3C%2Fg%3E%3Cg%20font-size%3D%2212%22%20fill%3D%22currentColor%22%3E%3Ctext%20x%3D%2215%22%20y%3D%2223%22%3EVA%20%3D%208.70596%20Vpk%3C%2Ftext%3E%3Ctext%20x%3D%22115%22%20y%3D%2266%22%20text-anchor%3D%22end%22%20fill%3D%22%23E99138%22%3ER4%3C%2Ftext%3E%3Ctext%20x%3D%22115%22%20y%3D%2281%22%20text-anchor%3D%22end%22%20fill%3D%22%23E99138%22%3E100%20%CE%A9%3C%2Ftext%3E%3Ctext%20x%3D%22115%22%20y%3D%22132%22%20text-anchor%3D%22end%22%3ERV1%3C%2Ftext%3E%3Ctext%20x%3D%22115%22%20y%3D%22147%22%20text-anchor%3D%22end%22%3E10%20k%CE%A9%3C%2Ftext%3E%3Ctext%20x%3D%22292%22%20y%3D%2290%22%20text-anchor%3D%22end%22%3EVB%3C%2Ftext%3E%3Ctext%20x%3D%22189%22%20y%3D%2274%22%20fill%3D%22%23E99138%22%3E%CE%94VR4%3C%2Ftext%3E%3Ctext%20x%3D%2249%22%20y%3D%2268%22%20fill%3D%22%23648de5%22%3EI%3C%2Ftext%3E%3C%2Fg%3E%3C%2Fsvg%3E)
The potentiometer wiper is assumed
to be unloaded.

The complete resistance track
represents a constant resistive
load connected to the buffer.

$$
R_4=100\ \Omega
$$

$$
R_L=10000\ \Omega
$$

##### 4.7.2.1 Voltage Transfer Ratio

$$
V_A=I(R_4+R_L)
$$

$$
V_B=IR_L
$$

$$
A_{ISO}=\frac{R_L}{R_4+R_L}
$$
$$
A_{ISO}=0,99009901 \mathrm{V/V}
$$

##### 4.7.2.2 Insertion Loss

$$
L_{ISO}=20\log_{10}(A_{ISO})
$$
$$
L_{ISO}=-0,08642748 \ \mathrm{dB}
$$

##### 4.7.2.3 Relative Amplitude Loss

$$
K_{ISO}=(1-A_{ISO})\cdot100\%
$$
$$
K_{ISO}= 0,990099 \ \%
$$

#### 4.7.3 Maximum Signal Voltage Drop

The intended reference peak voltage
is inherited from the previous BRICKs.

$$
V_{A,PK}=8.70596\ \mathrm V
$$

This voltage is used as an assumed
output amplitude for calculation.

Its actual linear availability
remains subject to common-mode
and output swing verification.

##### 4.7.3.1 Peak Output Current

$$
I_{OUT,PK}=
\frac{V_{A,PK}}{R_4+R_L}
$$

$$
I_{OUT,PK}=0,00086198 \ \mathrm{A} \approx 0,86198 \ \mathrm{mA}
$$

##### 4.7.3.2 Voltage Drop Across R4

$$
V_{R4,PK}=I_{OUT,PK}R_4
$$
$$
V_{R4,PK}=86,198 \ \mathrm{mV}
$$

##### 4.7.3.3 Load Voltage

$$
V_{B,PK}=V_{A,PK}-V_{R4,PK}
$$
$$
V_{B,PK}=8,619762 \ \mathrm{V}
$$

Alternatively:

$$
V_{B,PK}=V_{A,PK}A_{ISO}
$$

Both equations must produce
equivalent results.

#### 4.7.4 Power Dissipation

For a symmetrical sinusoidal signal,
the average resistor power is
calculated using the RMS current.

##### 4.7.4.1 RMS Output Current

$$
I_{OUT,RMS}=
\frac{I_{OUT,PK}}{\sqrt{2}}
$$
$$
I_{OUT,RMS}= 0,6095119 \ \mathrm{mA}
$$

##### 4.7.4.2 Resistor Power Dissipation

$$
P_{R4}=I_{OUT,RMS}^2R_4
$$

$$
P_{R4}=\frac{I_{OUT,PK}^2R_4}{2}
$$
$$
P_{R4}=37,15047562 \micro\mathrm{W}
$$

##### 4.7.4.3 Power Rating Utilization

A preliminary resistor power
rating is assumed.

$$
P_{RATED}=0.25\ \mathrm W
$$

$$
K_{P,R4}=
\frac{P_{R4}}{P_{RATED}}\cdot100\%
$$
$$
K_{P,R4}=0,01486019 \%
$$

The calculation represents normal
sinusoidal operating conditions.

Fault conditions and temperature
derating are excluded.

#### 4.7.5 Capacitive Load Isolation
![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system%2C%20%26quot%3Bsystem-ui%26quot%3B%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20sans-serif%22%20font-weight%3D%22430%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb\(26%2C%2028%2C%2031\)%22%20viewBox%3D%220%200%20350%20185%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Cg%20stroke%3D%22currentColor%22%20stroke-width%3D%221.5%22%20fill%3D%22none%22%3E%3Cpath%20d%3D%22M10%2045%20H78%20M128%2045%20H330%20M190%2045%20V75%20M190%20130%20V153%20M290%2045%20V91%20M275%2091%20H305%20M275%20100%20H305%20M290%20100%20V153%20M190%20153%20H290%20M240%20153%20V165%20M226%20165%20H254%20M231%20171%20H249%20M236%20177%20H244%22%2F%3E%3Crect%20x%3D%2278%22%20y%3D%2237%22%20width%3D%2250%22%20height%3D%2216%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222%22%2F%3E%3Crect%20x%3D%22182%22%20y%3D%2275%22%20width%3D%2216%22%20height%3D%2255%22%2F%3E%3Ccircle%20cx%3D%22190%22%20cy%3D%2245%22%20r%3D%223%22%20fill%3D%22currentColor%22%2F%3E%3Ccircle%20cx%3D%22290%22%20cy%3D%2245%22%20r%3D%223%22%20fill%3D%22currentColor%22%2F%3E%3C%2Fg%3E%3Cg%20font-size%3D%2211%22%20fill%3D%22currentColor%22%3E%3Ctext%20x%3D%2210%22%20y%3D%2230%22%3EVA%3C%2Ftext%3E%3Ctext%20x%3D%22103%22%20y%3D%2225%22%20text-anchor%3D%22middle%22%20fill%3D%22%23E99138%22%3ER4%20%3D%20100%20%CE%A9%3C%2Ftext%3E%3Ctext%20x%3D%22330%22%20y%3D%2230%22%20text-anchor%3D%22end%22%3EVB%3C%2Ftext%3E%3Ctext%20x%3D%22171%22%20y%3D%2298%22%20text-anchor%3D%22end%22%3ERL%3C%2Ftext%3E%3Ctext%20x%3D%22171%22%20y%3D%22114%22%20text-anchor%3D%22end%22%3E10%20k%CE%A9%3C%2Ftext%3E%3Ctext%20x%3D%22268%22%20y%3D%2283%22%20text-anchor%3D%22end%22%20fill%3D%22%23648de5%22%3ECL%3C%2Ftext%3E%3Ctext%20x%3D%22267%22%20y%3D%22118%22%20text-anchor%3D%22end%22%20fill%3D%22%23648de5%22%3EVariable%3C%2Ftext%3E%3C%2Fg%3E%3C%2Fsvg%3E)
A capacitive load connected to the
operational amplifier output may
influence feedback-loop stability.

The isolation resistor separates
the capacitive load from the
operational amplifier output node.

This section evaluates only the
passive output RC network.

##### 4.7.5.1 Equivalent Thévenin Resistance

Assuming an ideal zero-impedance
voltage source before R4:

$$
R_{TH,OUT}=R_4\parallel R_L
$$

$$
R_{TH,OUT}=
\frac{R_4R_L}{R_4+R_L}
$$
$$
R_{TH,OUT}=99,00990099 \Omega
$$

##### 4.7.5.2 Capacitive Load Cutoff Frequency

**Test case A:**
$$
f_{C,OUT-100pF}=
\frac{1}{2\pi R_{TH,OUT}C_L}
$$
$$
f_{C,OUT-100pF}=
\frac{1}{2\pi \cdot 99,00990099\Omega \cdot 0.0000000001F}
$$
$$
f_{C,OUT-100pF}=
\frac{1}{0,00000006}
$$
$$
f_{C,OUT-100pF}=16 074 649,2522975 Hz
$$
**Test case B:**
$$
f_{C,OUT-1nF}=
\frac{1}{2\pi R_{TH,OUT}C_L}
$$
$$
f_{C,OUT-1nF}=
\frac{1}{2\pi \cdot 99,00990099\Omega \cdot 0.000000001F}
$$
$$
f_{C,OUT-1nF}=
\frac{1}{0,00000062}
$$
$$
f_{C,OUT-1nF}=1 607 464,92522975 Hz
$$

**Test case C:**
$$
f_{C,OUT-10nF}=
\frac{1}{2\pi R_{TH,OUT}C_L}
$$
$$
f_{C,OUT-10nF}=
\frac{1}{2\pi \cdot 99,00990099\Omega \cdot 0.00000001F}
$$
$$
f_{C,OUT-10nF}=
\frac{1}{0,00000622}
$$
$$
f_{C,OUT-10nF}=160 746,49252298 Hz
$$


The following hypothetical load
capacitances are evaluated:

| Test case | Load capacitance |
|---|---:|
| A | 100 pF |
| B | 1 nF |
| C | 10 nF |

These values are exploratory test
conditions, not measured circuit
capacitances.

##### 4.7.5.3 Nyquist Attenuation
![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system%2C%20%26quot%3Bsystem-ui%26quot%3B%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20sans-serif%22%20font-weight%3D%22430%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb\(26%2C%2028%2C%2031\)%22%20viewBox%3D%220%200%20350%20225%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Cline%20x1%3D%2242%22%20x2%3D%22330%22%20y1%3D%2225%22%20y2%3D%2225%22%20stroke%3D%22currentColor%22%20opacity%3D%22.12%22%2F%3E%3Ctext%20x%3D%2234%22%20y%3D%2229%22%20text-anchor%3D%22end%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3E0%3C%2Ftext%3E%3Cline%20x1%3D%2242%22%20x2%3D%22330%22%20y1%3D%2252%22%20y2%3D%2252%22%20stroke%3D%22currentColor%22%20opacity%3D%22.12%22%2F%3E%3Ctext%20x%3D%2234%22%20y%3D%2256%22%20text-anchor%3D%22end%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3E-10%3C%2Ftext%3E%3Cline%20x1%3D%2242%22%20x2%3D%22330%22%20y1%3D%2279%22%20y2%3D%2279%22%20stroke%3D%22currentColor%22%20opacity%3D%22.12%22%2F%3E%3Ctext%20x%3D%2234%22%20y%3D%2283%22%20text-anchor%3D%22end%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3E-20%3C%2Ftext%3E%3Cline%20x1%3D%2242%22%20x2%3D%22330%22%20y1%3D%22106%22%20y2%3D%22106%22%20stroke%3D%22currentColor%22%20opacity%3D%22.12%22%2F%3E%3Ctext%20x%3D%2234%22%20y%3D%22110%22%20text-anchor%3D%22end%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3E-30%3C%2Ftext%3E%3Cline%20x1%3D%2242%22%20x2%3D%22330%22%20y1%3D%22133%22%20y2%3D%22133%22%20stroke%3D%22currentColor%22%20opacity%3D%22.12%22%2F%3E%3Ctext%20x%3D%2234%22%20y%3D%22137%22%20text-anchor%3D%22end%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3E-40%3C%2Ftext%3E%3Cline%20x1%3D%2242%22%20x2%3D%22330%22%20y1%3D%22160%22%20y2%3D%22160%22%20stroke%3D%22currentColor%22%20opacity%3D%22.12%22%2F%3E%3Ctext%20x%3D%2234%22%20y%3D%22164%22%20text-anchor%3D%22end%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3E-50%3C%2Ftext%3E%3Cline%20x1%3D%2242%22%20x2%3D%22330%22%20y1%3D%22187%22%20y2%3D%22187%22%20stroke%3D%22currentColor%22%20opacity%3D%22.12%22%2F%3E%3Ctext%20x%3D%2234%22%20y%3D%22191%22%20text-anchor%3D%22end%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3E-60%3C%2Ftext%3E%3Cline%20x1%3D%2242%22%20x2%3D%2242%22%20y1%3D%2225%22%20y2%3D%22187%22%20stroke%3D%22currentColor%22%20opacity%3D%22.08%22%2F%3E%3Ctext%20x%3D%2242%22%20y%3D%22202%22%20text-anchor%3D%22middle%22%20font-size%3D%229%22%20fill%3D%22currentColor%22%3E100%3C%2Ftext%3E%3Cline%20x1%3D%2290%22%20x2%3D%2290%22%20y1%3D%2225%22%20y2%3D%22187%22%20stroke%3D%22currentColor%22%20opacity%3D%22.08%22%2F%3E%3Ctext%20x%3D%2290%22%20y%3D%22202%22%20text-anchor%3D%22middle%22%20font-size%3D%229%22%20fill%3D%22currentColor%22%3E1k%3C%2Ftext%3E%3Cline%20x1%3D%22138%22%20x2%3D%22138%22%20y1%3D%2225%22%20y2%3D%22187%22%20stroke%3D%22currentColor%22%20opacity%3D%22.08%22%2F%3E%3Ctext%20x%3D%22138%22%20y%3D%22202%22%20text-anchor%3D%22middle%22%20font-size%3D%229%22%20fill%3D%22currentColor%22%3E10k%3C%2Ftext%3E%3Cline%20x1%3D%22186%22%20x2%3D%22186%22%20y1%3D%2225%22%20y2%3D%22187%22%20stroke%3D%22currentColor%22%20opacity%3D%22.08%22%2F%3E%3Ctext%20x%3D%22186%22%20y%3D%22202%22%20text-anchor%3D%22middle%22%20font-size%3D%229%22%20fill%3D%22currentColor%22%3E100k%3C%2Ftext%3E%3Cline%20x1%3D%22234%22%20x2%3D%22234%22%20y1%3D%2225%22%20y2%3D%22187%22%20stroke%3D%22currentColor%22%20opacity%3D%22.08%22%2F%3E%3Ctext%20x%3D%22234%22%20y%3D%22202%22%20text-anchor%3D%22middle%22%20font-size%3D%229%22%20fill%3D%22currentColor%22%3E1M%3C%2Ftext%3E%3Cline%20x1%3D%22282%22%20x2%3D%22282%22%20y1%3D%2225%22%20y2%3D%22187%22%20stroke%3D%22currentColor%22%20opacity%3D%22.08%22%2F%3E%3Ctext%20x%3D%22282%22%20y%3D%22202%22%20text-anchor%3D%22middle%22%20font-size%3D%229%22%20fill%3D%22currentColor%22%3E10M%3C%2Ftext%3E%3Cline%20x1%3D%22330%22%20x2%3D%22330%22%20y1%3D%2225%22%20y2%3D%22187%22%20stroke%3D%22currentColor%22%20opacity%3D%22.08%22%2F%3E%3Ctext%20x%3D%22330%22%20y%3D%22202%22%20text-anchor%3D%22middle%22%20font-size%3D%229%22%20fill%3D%22currentColor%22%3E100M%3C%2Ftext%3E%3Cdefs%3E%3CclipPath%20id%3D%22outPlot%22%3E%3Crect%20x%3D%2242%22%20y%3D%2220%22%20width%3D%22288%22%20height%3D%22167%22%2F%3E%3C%2FclipPath%3E%3C%2Fdefs%3E%3Cg%20clip-path%3D%22url\(%23outPlot\)%22%3E%3Cpath%20d%3D%22M42%2025.233354229642757%20L43.2%2025.233354235179963%20L44.4%2025.23335424139281%20L45.6%2025.233354248363735%20L46.8%2025.233354256185248%20L48%2025.233354264961125%20L49.2%2025.233354274807823%20L50.4%2025.233354285855995%20L51.6%2025.233354298252255%20L52.8%2025.233354312161087%20L54%2025.233354327767046%20L55.2%2025.233354345277228%20L56.4%2025.233354364923972%20L57.6%2025.233354386967978%20L58.8%2025.233354411701765%20L60%2025.233354439453528%20L61.2%2025.233354470591518%20L62.4%2025.233354505528915%20L63.599999999999994%2025.233354544729323%20L64.8%2025.233354588712903%20L66%2025.23335463806329%20L67.2%2025.233354693435334%20L68.4%2025.23335475556379%20L69.6%2025.233354825273064%20L70.8%2025.23335490348816%20L72%2025.233354991246934%20L73.2%2025.233355089713896%20L74.4%2025.23335520019565%20L75.6%2025.23335532415821%20L76.8%2025.233355463246493%20L78%2025.23335561930611%20L79.19999999999999%2025.233355794407874%20L80.4%2025.233355990875285%20L81.6%2025.23335621131534%20L82.8%2025.233356458653148%20L84%2025.233356736170723%20L85.19999999999999%2025.233357047550555%20L86.4%2025.233357396924468%20L87.6%2025.23335778892843%20L88.8%2025.233358228764097%20L90%2025.23335872226781%20L91.19999999999999%2025.233359275988057%20L92.4%2025.233359897272365%20L93.6%2025.233360594364783%20L94.8%2025.23336137651529%20L96%2025.233362254102534%20L97.19999999999999%2025.23336323877154%20L98.4%2025.23336434358823%20L99.6%2025.233365583212827%20L100.8%2025.233366974094345%20L102%2025.23336853468888%20L103.19999999999999%2025.233370285704495%20L104.4%2025.233372250376018%20L105.6%2025.233374454773337%20L106.8%2025.233376928147315%20L108%2025.23337970331794%20L109.2%2025.233382817109813%20L110.39999999999999%2025.23338631084078%20L111.6%2025.23339023087015%20L112.8%2025.23339462921389%20L114%2025.23339956423477%20L115.2%2025.233405101416796%20L116.39999999999999%2025.2334113142341%20L117.6%2025.23341828512585%20L118.8%2025.2334261065901%20L120%2025.233434882411125%20L121.2%2025.233444729036446%20L122.39999999999999%2025.23345577712192%20L123.6%2025.233468173265322%20L124.8%2025.233482081951376%20L126%2025.233497687734165%20L127.2%2025.233515197685723%20L128.39999999999998%2025.233534844143378%20L129.6%2025.23355688779224%20L130.8%2025.23358162112373%20L132%2025.233609372315993%20L133.2%2025.233640509587655%20L134.39999999999998%2025.233675446082646%20L135.6%2025.233714645350837%20L136.8%2025.23375862749714%20L138%2025.233807976080563%20L139.2%2025.233863345854616%20L140.39999999999998%2025.233925471451663%20L141.6%2025.233995177126193%20L142.8%2025.234073387686088%20L144%2025.234161140756605%20L145.2%2025.234259600539353%20L146.39999999999998%2025.2343700732484%20L147.6%2025.23449402442763%20L148.8%2025.234633098378367%20L150%2025.234789139953985%20L151.2%2025.234964219009484%20L152.39999999999998%2025.235160657828768%20L153.6%2025.235381061891566%20L154.8%2025.235628354385675%20L156%2025.235905814919228%20L157.2%2025.23621712294261%20L158.39999999999998%2025.236566406451082%20L159.6%2025.236958296607884%20L160.8%2025.237397989004506%20L162%2025.23789131236085%20L163.2%2025.23844480556391%20L164.39999999999998%2025.239065804051133%20L165.6%2025.239762536664294%20L166.8%2025.240544234233436%20L168%2025.241421251299474%20L169.2%2025.242405202550113%20L170.4%2025.243509115728358%20L171.6%2025.244747602978602%20L172.79999999999998%2025.246137052823077%20L174%2025.247695845214665%20L175.2%2025.24944459239213%20L176.4%2025.251406408573285%20L177.6%2025.25360721186331%20L178.79999999999998%2025.25607606213105%20L180%2025.258845539018562%20L181.2%2025.261952164700386%20L182.4%2025.265436876500658%20L183.6%2025.26934555500992%20L184.79999999999998%2025.273729613919578%20L186%2025.278646658410388%20L187.2%2025.284161219589897%20L188.4%2025.29034557316915%20L189.6%2025.297280651294784%20L190.79999999999998%2025.30505705719968%20L192%2025.313776193090046%20L193.2%2025.323551512430463%20L194.4%2025.334509908495626%20L195.6%2025.346793251694688%20L196.79999999999998%2025.360560088697348%20L198%2025.37598751674388%20L199.2%2025.393273246632695%20L200.4%2025.412637867659484%20L201.6%2025.43432732712074%20L202.79999999999998%2025.4586156357565%20L204%2025.485807808528843%20L205.2%2025.516243047220318%20L206.4%2025.55029816726197%20L207.6%2025.58839126570228%20L208.79999999999998%2025.630985620011273%20L210%2025.6785937981556%20L211.2%2025.731781948739293%20L212.4%2025.791174225639377%20L213.6%2025.85745728415809%20L214.79999999999998%2025.931384765009998%20L216%2026.01378165832337%20L217.2%2026.10554841230565%20L218.4%2026.207664620617727%20L219.6%2026.32119208950924%20L220.79999999999998%2026.447277051565475%20L222%2026.587151259292767%20L223.2%2026.7421316612274%20L224.4%2026.91361833908891%20L225.6%2027.10309037080411%20L226.79999999999998%2027.312099285794723%20L228%2027.54225980099112%20L229.2%2027.79523757386321%20L230.4%2028.072733786970815%20L231.6%2028.376466490264907%20L232.79999999999998%2028.708148773265265%20L234%2029.069464016421186%20L235.2%2029.46203867214753%20L236.4%2029.88741323904788%20L237.6%2030.347012300794987%20L238.79999999999998%2030.842114683454504%20L240%2031.373824919435698%20L241.2%2031.94304727160011%20L242.4%2032.550463550724466%20L243.6%2033.196515844626404%20L244.79999999999998%2033.88139506923087%20L246%2034.60503596343877%20L247.2%2035.367118804171085%20L248.4%2036.16707774658106%20L249.6%2037.00411533198232%20L250.79999999999998%2037.877222386098275%20L252%2038.785202280420854%20L253.2%2039.726698367939015%20L254.4%2040.70022333822243%20L255.6%2041.70418926176268%20L256.79999999999995%2042.73693719638793%20L258%2043.796765390128186%20L259.2%2044.881955313001%20L260.4%2045.990794963097905%20L261.6%2047.121599101177836%20L262.79999999999995%2048.2727262581579%20L264%2049.44259252177479%20L265.2%2050.62968223731784%20L266.4%2051.83255585175459%20L267.6%2053.04985519281655%20L268.79999999999995%2054.28030650870359%20L270%2055.522721605037994%20L271.2%2056.77599740886631%20L272.4%2058.03911426993029%20L273.6%2059.31113328155621%20L274.79999999999995%2060.59119287104153%20L276%2061.878504875236%20L277.2%2063.172350283242956%20L278.4%2064.47207479627748%20L279.6%2065.77708432561579%20L280.79999999999995%2067.08684052374525%20L282%2068.40085642144267%20L283.2%2069.7186922245047%20L284.4%2071.03995130803418%20L285.6%2072.36427643324603%20L286.79999999999995%2073.69134620137109%20L288%2075.02087175105926%20L289.2%2076.35259369937691%20L290.4%2077.68627932175666%20L291.6%2079.0217199628035%20L292.79999999999995%2080.35872866744988%20L294%2081.69713802037509%20L295.2%2083.03679818067528%20L296.4%2084.3775750983518%20L297.6%2085.71934889914543%20L298.8%2087.06201242448768%20L300%2088.40546991379045%20L301.2%2089.74963581687922%20L302.4%2091.09443372505568%20L303.59999999999997%2092.43979541000346%20L304.8%2093.78565996050197%20L306%2095.13197300766903%20L307.2%2096.47868603018654%20L308.4%2097.82575573167836%20L309.59999999999997%2099.1731434830851%20L310.8%20100.52081482351826%20L312%20101.8687390136757%20L313.2%20103.21688863645167%20L314.4%20104.56523923989013%20L315.59999999999997%20105.9137690180983%20L316.8%20107.2624585261698%20L318%20108.61129042556095%20L319.2%20109.96024925671945%20L320.4%20111.3093212360926%20L321.59999999999997%20112.65849407493447%20L322.8%20114.00775681759723%20L324%20115.35709969723459%20L325.2%20116.70651400705765%20L326.4%20118.05599198548173%20L327.59999999999997%20119.40552671367556%20L328.8%20120.75511202418211%20L330%20122.10474241942173%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222.5%22%20fill%3D%22none%22%2F%3E%3Cline%20x1%3D%22243.89479226037733%22%20x2%3D%22243.89479226037733%22%20y1%3D%2225%22%20y2%3D%22187%22%20stroke%3D%22%23E99138%22%20stroke-dasharray%3D%224%203%22%20opacity%3D%22.6%22%2F%3E%3Cline%20x1%3D%22143.50132724314432%22%20x2%3D%22143.50132724314432%22%20y1%3D%2225%22%20y2%3D%22187%22%20stroke%3D%22%23648de5%22%20stroke-dasharray%3D%224%203%22%2F%3E%3C%2Fg%3E%3Ctext%20x%3D%22143.50132724314432%22%20y%3D%2215%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22%23648de5%22%3ENyquist%3C%2Ftext%3E%3Ctext%20x%3D%2210%22%20y%3D%2213%22%20fill%3D%22currentColor%22%20font-size%3D%2210%22%3EdB%3C%2Ftext%3E%3Ctext%20x%3D%22185%22%20y%3D%22221%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20font-size%3D%2210%22%3EFrequency%20\(Hz\)%3C%2Ftext%3E%3C%2Fsvg%3E)
$$
f_N=13020\ \mathrm{Hz}
$$

The additional capacitive attenuation
is normalized to the resistive
midband voltage transfer ratio.

$$
A_{CL,N}=
\frac{1}
{\sqrt{1+\left(\frac{f_N}{f_{C,OUT}}\right)^2}}
$$
$$
A_{CL,N}=
\frac{1}
{\sqrt{1+\left(\frac{13020}{160 746,49252298 }\right)^2}}
$$
$$
A_{CL,N}=
\frac{1}
{1,0032749}
$$
$$
A_{CL,N}=0,99673579
$$


$$
L_{CL,N}=20\log_{10}(A_{CL,N})
$$
$$
\boxed {L_{CL,N}=-0,02839897}
$$

The largest hypothetical capacitive
load is evaluated at Nyquist.

$$
C_L=10\ \mathrm{nF}
$$

The total passive network
attenuation is:

$$
L_{OUT,TOTAL}=L_{ISO}+L_{CL,N}
$$
$$
L_{OUT,TOTAL}=-0,11482645
$$

These calculations do not establish
operational amplifier stability.

#### 4.7.6 Maximum Permissible Isolation Resistance

A preliminary resistive insertion
loss criterion is introduced.

$$
L_{MAX}=0.1\ \mathrm{dB}
$$

This is an exploratory engineering
criterion, not an external standard.

##### 4.7.6.1 Minimum Voltage Transfer Ratio

$$
A_{MIN}=10^{-\frac{L_{MAX}}{20}}
$$
$$
A_{MIN}=0,98855309
$$

##### 4.7.6.2 Maximum Isolation Resistance

$$
A_{MIN}=
\frac{R_L}{R_{4,MAX}+R_L}
$$

$$
A_{MIN}(R_{4,MAX}+R_L)=R_L
$$

$$
A_{MIN}R_{4,MAX}=R_L(1-A_{MIN})
$$

$$
R_{4,MAX}=
R_L\left(\frac{1}{A_{MIN}}-1\right)
$$
$$
R_{4,MAX}=
10000\left(0,01157945\right)
$$
$$
R_{4,MAX}=115,7945426 \Omega
$$

##### 4.7.6.3 Resistance Design Margin

$$
M_{R4}=R_{4,MAX}-R_4
$$
$$
M_{R4}=15,7945426
$$

#### 4.7.7 Worst-Case Resistive Attenuation

The following preliminary component
tolerances are assumed.

![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system%2C%20%26quot%3Bsystem-ui%26quot%3B%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20sans-serif%22%20font-weight%3D%22430%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb\(26%2C%2028%2C%2031\)%22%20viewBox%3D%220%200%20340%20130%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Crect%20x%3D%2224%22%20y%3D%22100.03712828641895%22%20width%3D%2225%22%20height%3D%224.9628717135810465%22%20rx%3D%222%22%20fill%3D%22%23648de5%22%20opacity%3D%220.6%22%2F%3E%3Ctext%20x%3D%2236.5%22%20y%3D%22120%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3E22%3C%2Ftext%3E%3Crect%20x%3D%2269%22%20y%3D%2294.4107082504476%22%20width%3D%2225%22%20height%3D%2210.589291749552405%22%20rx%3D%222%22%20fill%3D%22%23648de5%22%20opacity%3D%220.6%22%2F%3E%3Ctext%20x%3D%2281.5%22%20y%3D%22120%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3E47%3C%2Ftext%3E%3Crect%20x%3D%22114%22%20y%3D%2289.69532424310957%22%20width%3D%2225%22%20height%3D%2215.304675756890438%22%20rx%3D%222%22%20fill%3D%22%23648de5%22%20opacity%3D%220.6%22%2F%3E%3Ctext%20x%3D%22126.5%22%20y%3D%22120%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3E68%3C%2Ftext%3E%3Crect%20x%3D%22159%22%20y%3D%2282.52885633025859%22%20width%3D%2225%22%20height%3D%2222.47114366974141%22%20rx%3D%222%22%20fill%3D%22%23E99138%22%20opacity%3D%221%22%2F%3E%3Ctext%20x%3D%22171.5%22%20y%3D%22120%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3E100%3C%2Ftext%3E%3Crect%20x%3D%22204%22%20y%3D%2278.0613349803423%22%20width%3D%2225%22%20height%3D%2226.93866501965771%22%20rx%3D%222%22%20fill%3D%22%23648de5%22%20opacity%3D%220.6%22%2F%3E%3Ctext%20x%3D%22216.5%22%20y%3D%22120%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3E120%3C%2Ftext%3E%3Crect%20x%3D%22249%22%20y%3D%2271.37658030399507%22%20width%3D%2225%22%20height%3D%2233.62341969600492%22%20rx%3D%222%22%20fill%3D%22%23648de5%22%20opacity%3D%220.6%22%2F%3E%3Ctext%20x%3D%22261.5%22%20y%3D%22120%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3E150%3C%2Ftext%3E%3Crect%20x%3D%22294%22%20y%3D%2255.855341846791454%22%20width%3D%2225%22%20height%3D%2249.144658153208546%22%20rx%3D%222%22%20fill%3D%22%23648de5%22%20opacity%3D%220.6%22%2F%3E%3Ctext%20x%3D%22306.5%22%20y%3D%22120%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3E220%3C%2Ftext%3E%3Cline%20x1%3D%2212%22%20x2%3D%22335%22%20y1%3D%2279%22%20y2%3D%2279%22%20stroke%3D%22%23dc6565%22%20stroke-dasharray%3D%224%203%22%2F%3E%3Ctext%20x%3D%22333%22%20y%3D%2272%22%20text-anchor%3D%22end%22%20font-size%3D%2210%22%20fill%3D%22%23dc6565%22%3E0.1%20dB%20limit%3C%2Ftext%3E%3Ctext%20x%3D%224%22%20y%3D%2212%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3ELoss%20magnitude%3C%2Ftext%3E%3C%2Fsvg%3E)


| Component | Nominal value | Tolerance |
|---|---:|---:|
| R4 | 100 Ω | ±1% |
| RV1 | 10 kΩ | ±20% |

Actual component tolerances require
verification after final part selection.

The maximum attenuation occurs
with maximum series resistance
and minimum load resistance.

$$
R_{4,MAX,WC}=R_4\cdot1.01
$$
$$
R_{4,MAX,WC}=101\Omega
$$

$$
R_{L,MIN,WC}=R_L\cdot0.8
$$
$$
R_{L,MIN,WC}=8000\Omega
$$

$$
A_{ISO,WC}=
\frac{R_{L,MIN,WC}}
{R_{4,MAX,WC}+R_{L,MIN,WC}}
$$
$$
A_{ISO,WC}=
\frac{8000}
{101+8000}
$$
$$
\boxed { A_{ISO,WC}=0,9875324 \ \mathrm{V/V} }
$$

$$
L_{ISO,WC}=20\log_{10}(A_{ISO,WC})
$$
$$
\boxed { L_{ISO,WC}=-0,1089729 \ \mathrm{dB} }
$$

The calculated attenuation must
be evaluated against the selected
0.1 dB resistive loss criterion.

Final isolation resistor selection
remains pending.

##### 4.7.7.1 Tolerance-Compensated Isolation Resistance

The nominal maximum isolation
resistance must account for the
minimum load resistance and the
positive isolation resistor
tolerance.

$$
R_{L,MIN}=8000\ \Omega
$$

$$
t_{R4}=0.01
$$

$$
A_{MIN}=
\frac{R_{L,MIN}}
{R_{4,NOM,MAX}(1+t_{R4})+R_{L,MIN}}
$$

Rearranging:

$$
R_{4,NOM,MAX}=
\frac{
R_{L,MIN}\left(\frac{1}{A_{MIN}}-1\right)
}{1+t_{R4}}
$$

$$
R_{4,NOM,MAX}=
\frac{8000(10^{0.1/20}-1)}{1.01}
$$

$$
\boxed{R_{4,NOM,MAX}\approx91.71844958\ \Omega}
$$

Alternative resistor candidates:

| R4 | Worst-case insertion loss | Criterion |
|---|---:|---|
| 82 Ω | -0.08945841 dB | PASS |
| 91 Ω | -0.09922114 dB | PASS |
| 100 Ω | -0.10897290 dB | FAIL |

These results apply exclusively
to the selected resistive
attenuation criterion.

Final isolation resistor selection
requires additional stability
and capacitive loading analysis.

#### 4.7.8 Engineering Evaluation

##### Resistive Voltage Transfer

The nominal voltage transfer ratio
of the output isolation network is:

$$
\boxed{A_{ISO}\approx0.99009901}
$$

The nominal resistive insertion loss is:

$$
\boxed{L_{ISO}\approx-0.08642748\ \mathrm{dB}}
$$

The relative amplitude loss is:

$$
\boxed{K_{ISO}\approx0.99009901\%}
$$

The nominal configuration satisfies
the preliminary 0.1 dB resistive
insertion loss criterion.

##### Maximum Signal Conditions

| Parameter | Calculated value |
|---|---:|
| Assumed source peak voltage | 8.70596 V |
| Peak output current | 0.86197624 mA |
| RMS output current | 0.60950924 mA |
| Peak R4 voltage drop | 86.19762376 mV |
| Load peak voltage | 8.61976238 V |

The actual availability of the
assumed output amplitude remains
subject to common-mode and output
swing limitations.

##### Power Dissipation

$$
\boxed{P_{R4}\approx37.15015171\ \mu\mathrm W}
$$

For an assumed 250 mW resistor:

$$
\boxed{K_{P,R4}\approx0.01486006\%}
$$

The calculated normal operating
power dissipation is negligible
relative to the assumed resistor
power rating.

Fault conditions and temperature
derating remain outside the scope
of this calculation.

##### Capacitive Loading

The equivalent resistance seen
by the hypothetical load
capacitance is:

$$
\boxed{R_{TH,OUT}\approx99.00990099\ \Omega}
$$

| Load capacitance | Cutoff frequency |
|---|---:|
| 100 pF | 16.074649 MHz |
| 1 nF | 1.607465 MHz |
| 10 nF | 160.746493 kHz |

For the 10 nF exploratory test
condition, the additional
attenuation at Nyquist is:

$$
\boxed{L_{CL,N}\approx-0.02839897\ \mathrm{dB}}
$$

The total passive network
attenuation is:

$$
\boxed{L_{OUT,TOTAL}\approx-0.11482644\ \mathrm{dB}}
$$

These calculations describe the
passive RC network only.

They do not establish operational
amplifier phase margin or
closed-loop stability.

##### Worst-Case Resistive Attenuation

| Parameter | Nominal | Worst-case |
|---|---:|---:|
| Isolation resistance | 100 Ω | 101 Ω |
| Load resistance | 10 kΩ | 8 kΩ |
| Voltage transfer ratio | 0.99009901 | 0.98753240 |
| Insertion loss | -0.08642748 dB | -0.10897290 dB |
| 0.1 dB criterion | PASS | FAIL |

The nominal maximum isolation
resistance without tolerance
compensation is:

$$
\boxed{R_{4,MAX}\approx115.79454260\ \Omega}
$$

The maximum permissible nominal
resistance including the assumed
component tolerances is:

$$
\boxed{R_{4,NOM,MAX}\approx91.71844958\ \Omega}
$$

##### Engineering Assessment

The preliminary 100 Ω isolation
resistor produces acceptable
nominal resistive attenuation.

However, the selected 0.1 dB
resistive attenuation criterion
is exceeded under the assumed
worst-case component tolerances.

An 82 Ω resistor is introduced
as an alternative candidate.

A 91 Ω resistor also satisfies
the modeled resistive criterion,
but provides less design margin.

No schematic modification is
introduced at this stage.

The final resistor value must
account for:

- Resistive insertion loss
- Potentiometer tolerance
- Actual wiper loading
- Capacitive load isolation
- Operational amplifier stability
- Output impedance
- Thermal noise
- Fault conditions

The 0.1 dB attenuation criterion,
250 mW power rating, hypothetical
capacitive loads and component
tolerances are preliminary
engineering assumptions.

The final isolation resistor
selection remains pending.

Refer to Section 4.16 for
stability and capacitive
loading analysis.

##### Mathematical QA

Initial result: 21/21 (100%).

Minor intermediate rounding
differences were accepted.

All submitted calculations
were consistent with the
defined preliminary model.

Mathematical verification completed
within the stated assumptions.

Experimental verification and
final component approval remain
pending.
### 4.8 Potentiometer Attenuation Analysis
![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system%2C%20%26quot%3Bsystem-ui%26quot%3B%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20sans-serif%22%20font-weight%3D%22430%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb\(26%2C%2028%2C%2031\)%22%20viewBox%3D%220%200%20350%20220%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Cg%20fill%3D%22none%22%20stroke%3D%22currentColor%22%20stroke-width%3D%221.5%22%20stroke-linejoin%3D%22round%22%3E%3Cpath%20d%3D%22M8%2060%20H50%20M50%2032%20V120%20L140%2076%20Z%20M140%2076%20H175%20M225%2076%20H280%20V107%20M50%2096%20H28%20V151%20H153%20V76%22%2F%3E%3Crect%20x%3D%22175%22%20y%3D%2268%22%20width%3D%2250%22%20height%3D%2216%22%2F%3E%3Crect%20x%3D%22272%22%20y%3D%22107%22%20width%3D%2216%22%20height%3D%2267%22%20stroke%3D%22%23E99138%22%20stroke-width%3D%222%22%2F%3E%3Cpath%20d%3D%22M280%20174%20V195%20M266%20195%20H294%20M271%20201%20H289%20M276%20207%20H284%20M339%20140%20H292%20M300%20135%20L292%20140%20L300%20145%22%20stroke-linecap%3D%22round%22%2F%3E%3Ccircle%20cx%3D%22153%22%20cy%3D%2276%22%20r%3D%223%22%20fill%3D%22currentColor%22%2F%3E%3Ccircle%20cx%3D%22280%22%20cy%3D%2276%22%20r%3D%223%22%20fill%3D%22currentColor%22%2F%3E%3C%2Fg%3E%3Cg%20font-size%3D%2211%22%20fill%3D%22currentColor%22%3E%3Ctext%20x%3D%228%22%20y%3D%2246%22%3EVin%3C%2Ftext%3E%3Ctext%20x%3D%2257%22%20y%3D%2264%22%20font-size%3D%2216%22%3E%2B%3C%2Ftext%3E%3Ctext%20x%3D%2257%22%20y%3D%22101%22%20font-size%3D%2216%22%3E%E2%88%92%3C%2Ftext%3E%3Ctext%20x%3D%2293%22%20y%3D%2279%22%20text-anchor%3D%22middle%22%3EU1A%3C%2Ftext%3E%3Ctext%20x%3D%2293%22%20y%3D%2222%22%20text-anchor%3D%22middle%22%3EOPA2134%3C%2Ftext%3E%3Ctext%20x%3D%22200%22%20y%3D%2243%22%20text-anchor%3D%22middle%22%3ER4%3C%2Ftext%3E%3Ctext%20x%3D%22200%22%20y%3D%2257%22%20text-anchor%3D%22middle%22%3E100%20%CE%A9%3C%2Ftext%3E%3Ctext%20x%3D%22153%22%20y%3D%2264%22%20text-anchor%3D%22middle%22%3EVA%3C%2Ftext%3E%3Ctext%20x%3D%22280%22%20y%3D%2264%22%20text-anchor%3D%22middle%22%3EVB%3C%2Ftext%3E%3Ctext%20x%3D%22261%22%20y%3D%22126%22%20text-anchor%3D%22end%22%20fill%3D%22%23E99138%22%20font-weight%3D%22bold%22%3ERV1%3C%2Ftext%3E%3Ctext%20x%3D%22261%22%20y%3D%22142%22%20text-anchor%3D%22end%22%20fill%3D%22%23E99138%22%3E10%20k%CE%A9%20LOG%3C%2Ftext%3E%3Ctext%20x%3D%22339%22%20y%3D%22129%22%20text-anchor%3D%22end%22%3EVW%3C%2Ftext%3E%3Ctext%20x%3D%22280%22%20y%3D%22219%22%20text-anchor%3D%22middle%22%3EGNDA%3C%2Ftext%3E%3C%2Fg%3E%3Crect%20x%3D%22194%22%20y%3D%2293%22%20width%3D%22151%22%20height%3D%2292%22%20rx%3D%225%22%20stroke%3D%22%23E99138%22%20stroke-dasharray%3D%224%203%22%20fill%3D%22%23E99138%22%20fill-opacity%3D%22.035%22%2F%3E%3C%2Fsvg%3E)


### 4.9 Output Impedance Analysis
### 4.10 Thermal Noise Analysis
### 4.11 Operational Amplifier Noise
### 4.12 Gain Bandwidth Product
### 4.13 Slew Rate Analysis
### 4.14 Power Supply Decoupling
### 4.15 Power Consumption and Thermal Analysis
### 4.16 Stability and Capacitive Loading
### 4.17 Worst-Case Analysis
### 4.18 Protection Circuit Compatibility

## 5. Engineering Decisions

## 6. Experimental Verification

- [x] Initial schematic
- [x] Datasheet review
- [x] Mathematical verification
- [x] Worst-case analysis
- [ ] Simulation
- [ ] Prototype
- [ ] Measurements

## 7. References

- Texas Instruments OPAx134 Datasheet
  Document SBOS058B
  https://www.ti.com/lit/ds/symlink/opa2134.pdf

---

*Understanding before implementation.*
