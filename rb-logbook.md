# ENPH 352 Optical Pumping of Rubidum - Logbook

## 2026-11-26 Lab Session 3


### Intro
> **Goal**: Complete data collection for Task 1 part 8, and the Transient Effects continuation. This means collecting transition frequency-coil current points for the two isotopes, then measuring the Larmor frequency versus applied RF amplitude from ringing when I make the RF field suddenly turn on.
>
> **Approach**: Task 1-8 asks me to measure the gyromagnetic frequency using. I will apply the optimum RF amplitude of 3.0V to strengthen the detector signal dips and measure at evenly spaced steps from 50 to 150 kHz. For the ringing, I will set the RF frequency to 150 kHz and fix the sweep coil current at the location of the Rb85 Zeeman resonance. Then I will multiply the RF output with a square wave modulation at 5 Hz and trigger the oscilloscope on the first falling edge of the detector signal to see the oscillation. Repeat with the Rb87 resonance which occurs at the higher sweep coil current setting.
>
> **Questions**: The question of distribution of valence electrons between hyperfine levels is especially important for 
Biggest question: should I expect the valence electrons to stay at the lowest-energy hyperfine level (F), or be spread between the hyperfine levels. I know statistical mechanics tells me to expect the first at low temperatures and the second at high temperatures, but where's the dividing line? (Take this to either the instructor or my class). Another question I have is what determines the width of the absorption peak for both the optical photon and RF photon absorption.

Investigation of the sweep monitor line width: zooming into a smaller timestep I see that the line width is created by a rough sinusoidal oscillation at 130 kHz (15.25 cycles in 12 divisions of 10 us each) and 20 mV peak-to-peak amplitude. I don't know where it comes from. The RF generator is off so that can't be the source. 

Note: to determine the nuclear spin, because it can only be an integer or a half-integer, I can make a confidence estimate like so. If the predicted spin is 3/2 from my lab data which measures the RF transition frequency (set) and horizontal magnetic field (uncertain due to coil construction), then I can ask the likelihood of observing my data given the predicted spin, and I would be confident in the answer if the likelihood ratios p(I=3/2 | data) / p(I=1 | data) and p(I=3/2 | data) / p(I=2 | data) are both very high. 

**THE LAST PERSON TO USE THE LAB TOOK OUT THE FREAKING POLARIZERS.**

15:30 - Gyromagnetic ratio points collected and written in the notebook. The data is collected with a dector gain of 50, RF amplitude = 3Vpp, RF gain = 4.

```py
# Expect a linear fit
rf_khz = [50, 75, 100, 125, 150]
I1_transition_rb85_mA = [ 408, 466, 522, 580, 636]
I2_transition_rb87_mA = [ 470, 554, 632, 718, 812] # cursor resolution +- 2 mV, line separation about 20 mV
```

16:00 - Optimum RF voltage taken at 150kHz, detector gain 50 and time constant 10ms, sweep time 5s.

| rf_gain | Vpp | drop87_mv |
|---|---|---|
|2|3|40|
|4|1.5|60|
|4|3|48|
|2|6|47|
|10|3|50|

Conclusion: the product of RF gain and Vpp is an indicator of the strength of the RF output, and the detector signal does not drop further when their product exceeds 12 Vpp. 

According to the manual, the maximum output current is 8Vpp -- check later that I'm not being thresholded by the RF amplifier output.

Now setting up the square-modulated signal to observe transient effects. rf_gain=4, Vpp=3, 150kHz. Detector gain = 100.
1. Set sweep field start to 812 mV and range to 0. Set the detector to maximum gain. Move the sweep field dial until the detector signal drops on the meter. Return the gain to the value used when taking oscilloscope measurements. The dial setting is actually 0.840 V. On the oscilloscope this shows as 808 mV. 
2. Note the detector signal levels when the RF is off (high level) versus on (low level). These are currently +18mV and -70mV for my setup. Set the trigger level in-between and on falling edge, I will use -30 mV.
3. Set a square wave modulation on the RF signal generator, Am modulation with 100% depth by square wave of 5 Hz.
4. The ringing amplitude is too small -- I suspect the rise time of the modulating square profile is not short enough. I find that reducing the RF amplitude cleans up the ringing into something nearing a sinusoid but does not increase its amplitude. 

The detector signal is being smoothed! I need to set the time const smaller -- 'minimum' is not usable because the signal is very noisy, but 1ms exposes a shorter ringing of larger amplitude which I had not seen before. It is the true ringing which I expect.

Traces and image saved to USB.

### Conclusion

Great!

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
> **Next steps**: I still need to complete Task 1-8, measurement of the transition frequency vs coil current for each isotope. I suppose, to confirm that the transition occurs ~~when the energy is constant~~ when the RF photon energy matches the Zeeman energy level splitting. So I should expect to see the RF transition frequency to scale linearly with the total horizontal magnetic field, and hence the difference between the sweep coil current and the zero-field current ~320 mA.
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