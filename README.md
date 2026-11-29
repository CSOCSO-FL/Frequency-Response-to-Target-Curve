# Frequency Response to Target Curve

Convert REW measurements into Dirac target curves based on the natural response of your speakers, with optional curve shaping built in.

**[Open the tool](https://csocso-fl.github.io/Frequency-Response-to-Target-Curve/)**

## 1. Prepare your system

- Set your AVR listening mode to **Direct**, or turn **Dirac OFF** and set all speakers to **Full Bandwidth (Large)**.
- Position your measurement microphone at your main listening position and load its calibration file in REW.
- Download and unzip the [OCA measurement sweep files](https://drive.google.com/file/d/1APNO_yTseoPoBoyfwyjGLBTFat8g20_4/view?usp=sharing).

## 2. Measure your speakers

1. Open the REW measurement window and select **From file** under Playback.
2. Load the `1MMeasSweep_0_to_24000_-12_dBFS_48k_Float_L_refR.wav` WAV sweep file and name the measurement (FL, FR, C, SL, SR, etc.).
3. Adjust your AVR volume so that the measurement is approximately **75 dB SPL**. Reference volume (0 dB master volume) may be appropriate, but start lower and increase as needed.
4. Click **Start** in REW, then play the corresponding MP4 file from the extracted files. For example, `1M_0_to_24000_48k_FL.mp4` for the front left speaker.
5. Repeat for all speakers you have.

6. <img width="1284" height="973" alt="image" src="https://github.com/user-attachments/assets/a1df673f-c2cb-4aff-8bc9-1968bb4de7c3" />


HDMI audio passthrough may need to be enabled on your playback device. Make sure the correct speaker is playing the sweep.


## 3. Level-align your measurements

1. Open the **All SPL** tab and select all speaker measurements.
2. Click **Actions**, select **1/1 smoothing**, then click **Apply smoothing**.
3. Click **Measurement actions** and select a speaker.
4. Adjust the **SPL offset** and click **Add offset to data** so that the response crosses **75 dB at 1 kHz**.
5. Repeat for every speaker.
6. Close the Measurement actions window, select **1/6 smoothing**, and click **Apply smoothing**.

This adjusts the measurement data in REW, not the speaker levels on the AVR.

<img width="1507" height="891" alt="image" src="https://github.com/user-attachments/assets/a3dd91fb-bd16-4d66-ac00-fdcf9b419070" />


## 4. Average your speaker pairs

In the All SPL tab, select only FL and FR, then click **Actions → dB average**. Rename the resulting measurement **FLFR**.

Repeat for SL and SR (SLSR), surround backs, and each applicable pair of Atmos speakers. Individual speakers such as the center channel do not need to be averaged.

<img width="1578" height="910" alt="image" src="https://github.com/user-attachments/assets/d9fb2361-a17a-49fc-a5b1-7b7f3020d656" />


## 5. Export your measurements from REW

Select File > Export > Export all measurements as txt

<img width="1083" height="1068" alt="image" src="https://github.com/user-attachments/assets/2c17a1ab-672f-4b7f-b442-f2f386ebcd4d" />

## 6. Generate your target curves

1. Upload all exported TXT files into the tool. You can also paste the contents of a single measurement.
2. Leave the default output range at **15–20,000 Hz** and resolution at **18 breakpoints per octave** unless you wish to change them.
3. Leave optional curve shaping neutral for now.
4. Click **Generate target curve** and use the measurement dropdown to review the curves.
5. Click **Download All (ZIP)** and extract the files into a folder.

Each measurement must include **500–2,000 Hz**. The tool sets the average of that band to **0 dB**.

## 7. Apply the target curves in Dirac Live

Import the generated `.targetcurve` files into their corresponding Dirac speaker groups.

**Reset the correction curtains to allow full-bandwidth correction. Do not set the right curtain to 500 Hz.**

Review the curves against the measured responses before exporting the filters.

## 8. Optional: Customize your sound

To add more treble roll-off or boost the high frequencies, return to the tool and use **Optional Curve Shaping**.

For additional treble roll-off, try:

- **High transition:** −1 dB
- **Treble / end:** −3 dB
- **Bass adjustments:** 0 dB for now

These are only starting points. Adjust them to your preference.

Click **Generate target curve** again and compare the original and shaped curves on the graph. Download the ZIP, extract it, and import the new curves into Dirac Live.

The graph stays visible while you edit. Click **Generate** to apply changes or **Reset shaping to neutral** to remove them.

Uploaded filenames are preserved in downloads. Everything runs locally in your browser. Nothing needs to be installed to use the tool. No biquad conversion or separate curve-combining tool is needed for this workflow.

## 9. Optional: EQ the lower bass

Select your generated dB average and select EQ

<img width="838" height="493" alt="image" src="https://github.com/user-attachments/assets/80b598af-a155-4af9-8d87-3573374f8690" />

<img width="860" height="480" alt="image" src="https://github.com/user-attachments/assets/508104c6-178e-4fa2-b960-de96524b8dfe" />

Select miniDSP and 2x4HD
Speaker type none
room curve on and we will play with some of those numbers but first click Calculate target level from response

The room curve you gonna EQ to is entirely up to you:
<img width="929" height="351" alt="image" src="https://github.com/user-attachments/assets/8ea6ec14-2357-453c-9a7c-7b7ad45691bb" />

Lastly change the Range to 20 to 200 or 500. Its up to you. Cope the rest of the settings!
Hit Match Response to Range
Once done select Generate measurement from predicted.
Look at the predicted measurements in REW, Rename it (FL FR EQ) and export that and load it up in the Tool and convert it into a target curve

<img width="805" height="475" alt="image" src="https://github.com/user-attachments/assets/053f07e2-cf66-43aa-9e89-bf909256cc10" />

