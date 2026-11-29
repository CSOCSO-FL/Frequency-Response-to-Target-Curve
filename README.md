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

If you want to adjust the lower-frequency response before creating your Dirac target curves, you can use REW's EQ tool to generate a predicted response.

### Step 1: Open the EQ window

Select the dB-averaged measurement you created earlier (for example, **FLFR**), then click **EQ** in REW.

<img width="838" height="493" alt="image" src="https://github.com/user-attachments/assets/80b598af-a155-4af9-8d87-3573374f8690" />

### Step 2: Set up the equalizer and target

- Select **miniDSP** and **2x4HD** as the equalizer.
- Set **Speaker type** to **None**.
- Enable **Room Curve**.
- Click **Calculate target level from response** before adjusting the room curve.

<img width="860" height="480" alt="image" src="https://github.com/user-attachments/assets/508104c6-178e-4fa2-b960-de96524b8dfe" />

### Step 3: Customize your bass response

Adjust the room curve settings to your preference. The amount of bass boost and the shape of the curve are entirely up to you.

<img width="929" height="351" alt="image" src="https://github.com/user-attachments/assets/8ea6ec14-2357-453c-9a7c-7b7ad45691bb" />

### Step 4: Generate the predicted response

1. Under **Filter Tasks**, set the **Match Range** to **20–200 Hz**, or **20–500 Hz** if you want to extend the EQ higher.
2. Copy the remaining settings shown in the screenshot below.
3. Click **Match response to target**.
4. Once REW has calculated the filters, select **Generate measurement from predicted**.

<img width="805" height="475" alt="image" src="https://github.com/user-attachments/assets/053f07e2-cf66-43aa-9e89-bf909256cc10" />

### Step 5: Convert the predicted response into a Dirac target curve

1. Review the newly generated predicted measurement in REW.
2. Rename it so you can easily distinguish it from the original measurement (for example, **FLFR EQ**).
3. Export it as a TXT file using the same settings described in Step 5 of this guide.
4. Upload the TXT file into the target curve generator, generate the new target curve, and import it into the corresponding speaker group in Dirac Live.

The miniDSP equalizer is used here only to generate the predicted frequency response in REW. You do not need a physical miniDSP or to export and apply the calculated PEQ filters separately for this workflow.
