# III. Input Gain Control

**Project:** Project SP
**Date:** 2026-12-29
**Revision:** 0.4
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
### 4.5 Input Bias Current and DC Offset
### 4.6 Input Impedance Analysis
### 4.7 Output Isolation Resistor
### 4.8 Potentiometer Attenuation Analysis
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
