# ENPH 352 Optical Pumping of Rubidum - Logbook

## 2026-11-26 Lab Session 2

### Intro
> **Goal**: Complete data collection for Task 1 parts 6-8, and answer the questions. For the choose-your-adventure part, I want to pick Transient/Dynamic effects. I think this one is cool because it would importance in sensing of fast-changing magnetic fields of lesser or comparable strength to the Earth magnetic field. Part 1 is also useful for commercial devices packaged with a temperature sensor but without a temperature regulator. 
>
> **Approach**: Continue following the lab procedure. First, I will start the field sweep at the zero-field transition, so that I see one side. (The other should just appear mirrored.) Then, apply the RF field of 150 kHz and see if I can find two troughs in detector signal -- where the RF photons are the right wavelength to shuffle electrons out of the dark Zeeman level.
>
> **Questions**: Biggest question: should I expect the valence electrons to stay at the lowest-energy hyperfine level (F), or be spread between the hyperfine levels. I know statistical mechanics tells me to expect the first at low temperatures and the second at high temperatures, but where's the dividing line? (Take this to either the instructor or my class). Another question I have is what determines the width of the absorption peak for both the optical photon and RF photon absorption.

Paper notes: upload 3 pages "Coil current - field", "Oscilloscope setting", and "Adjust RF amplitude to optimize signal".

[Paper Notes 11-26](rb-notes-1226.pdf)

### Conclusion
> **Summary**: By applying a 150 kHz sine wave at 100 mVpp, I saw two dips in detector signal close to 0.2 and 0.3 Gauss of magnetic field. This is close to the lab manual example measurements on page 4-9. This would give a calculation for the parameter $g_F$, dependent on nuclear spin, of 1/3 and 1/2, the theoretical values for 85RB and 87R which I confirmed in the prelab. I further found that the voltage dip scales sublinearly with the applied RF amplitude, and does not increase beyond some threshold between 3Vpp and 10Vpp. I see no extra dips within my sweep range.
>
> **Next steps**: I still need to complete Task 1-8, measurement of the transition frequency vs coil current for each isotope. I suppose, to confirm that the transition occurs when the energy is constant.
>
> **Open Questions**: Why do the oscilloscope traces look so much more noisy than the calibration trace that I took last week? Why does this oscilloscope (Rigol DS1202-E) have no digital filtering option? Also, the previous two questions. I have not found time with Ismail to ask these questions.

## 2026-11-19 Lab Session 1

### Intro
> **Goal**: Read the apparatus lab manual and understand the performance, and if time permits then complete Task 1 Step 5, the Halmholtz Coil calibration.
>
> **Approach**: Actively read. I need to figure out what the instrument dials do, and I have a lot of questions about how this works.
>
> **Questions**: Biggest question: should I expect the valence electrons to stay at the lowest-energy hyperfine level (F), or be spread between the hyperfine levels. I know statistical mechanics tells me to expect the first at low temperatures and the second at high temperatures, but where's the dividing line? (Take this to either the instructor or my class). Another question I have is what determines the width of the absorption peak for both the optical photon and RF photon absorption. 

Corrections to prelab:
1. I should expect to see two peaks on each side of B=0 because the 85Rb and 87Rb isotopes have different $g_F$ and therefore energy spacing. 87Rb will have a 50% larger spacing because for 87Rb $g_F=±1/2$ which is that much larger than 85Rb's $g_F = ±1/3$.

14:45: turned on power to the Optical Pumping instrument. After a few minutes, the cell heater has increased to 50°C and the lamp, which is the large blue box facing the collimator and three filters, is glowing purple. 

15;12 Lab manual: Section 3 describes the experimental apparatus and operating limits for each part. The important notes I found are:
1. (Rubidium Discharge Lamp): The rubidium bulb has been isotopically enriched with 87Rb. It is filled with 50% 87Rb and 50% natural Rb. This equates to about 36% 85Rb and 64% 87Rb. (The lamp produces the 795nm light which is used in the experiments.)
2. (Detector) It is important that the pre-amp be operated at a gain setting such that the output is between -2.0 to -8.0 V to avoid saturating the pre-amp. (The right side of the instrument panel controls the Dectoror Amplifier and has dials for adjusting gain, offset, and lowpass filtering.)
3. (Detector) The detector inverts the signal from the preamp so that more light appears as a larger voltage on the meter or detector output. (The galvanometer also has a 1x and 2x setting)
4. (Detector) There is 80 uV (peak-to-peak) of 60 cycle pickup noise on the detector output.
5. (Alignment of Polarizers) For a quick alignment, set the linear polarizer at 45° and the ¼-wave plate at 0° or 90°. The light needs to go through the lienar polarizer before it passes through the ¼-wave plate.
6. The coil magnetic fields are: Vertical field max 1.5 Gauss, Horizontal sweep field 0.6 Gauss/Ampere and maximum 0.6 Gauss.Field controls are unipolar, to switch field direction reverse the banana plugs plugged into the bottom of the instrument panel.
7. Sweep field sense resistor is 1.0 Ohms, 1%.
8. Sweep field points from the lamp to the detector.

Section 3C. Optics tells how to align the plano-convex lenses (which act as collimators) with respect to the lamp and the detector to get the most parallel light. 

To finely align the polarizers: place two linear polarizers into the path. Rotate the first to 45°. Rotate the second (close to 135°) until the detector signal is minimal. Then, insert the ¼-wave plate before the second linear polarizer. Rotate (close to 0°) until the signal is maximal. If the light is perfectly circularly polarized, then rotating the second linear polarizer now will not change the signal. (This is what the second polarizer is for!)
- First linear polarizer was not set to 45°C. Now the intensity variation is between 3,3/8 and 3,1/2.

Better alignment can be done later.

Section 4B. Low Field Resonances is the Task 1 experiment. Figure 4B-1 shows where the optics should be placed, which is where they are now. 

16:49 I took a while to set up the oscilloscope, but I was able to get a trace which gives the magnetic field calibration. 
- Vertical field setting 2.72 on the dial.
- Horizontal field sweep 246ms/1s at the trough.

Vancouver: vertical field Down 50,023 nT; North 17715.6, East 4836.7.
 

### Reflection
> Progress: Magnetic calibration achieved, and I have a working understanding of the Optical Pumping Apparatus. Also, I saw the Zeeman effect and the effect of optical pumping on absorbance for the first time as the magnetic sweep that I did!
> 
> Next steps: Determine B from the calibration sweep and compare to the reference geomagnetic field in Vancouver. Try out the RF Generator and complete the rest of the lab.
> 
> Questions: Take the starting questions to the instructor. 