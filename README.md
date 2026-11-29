# Frequency Response to Target Curve

Convert REW measurements into Dirac target curves based on the natural response of your speakers, with optional curve shaping built in.

**[Open the tool](https://csocso-fl.github.io/Frequency-Response-to-Target-Curve/)**

## 1. Prepare your system

- Set your AVR listening mode to **Direct**, or turn **Dirac OFF** and set all speakers to **Full Bandwidth (Large)**.
- Position your measurement microphone at your main listening position and load its calibration file in REW.
- Download and unzip the [OCA measurement sweep files](https://drive.google.com/file/d/1APNO_yTseoPoBoyfwyjGLBTFat8g20_4/view?usp=sharing).

## 2. Measure your speakers

1. Open the REW measurement window and select **From file** under Playback.
2. Load the corresponding WAV sweep file and name the measurement (FL, FR, C, SL, SR, etc.).
3. Adjust your AVR volume so that the measurement is approximately **75 dB SPL**. Reference volume (0 dB master volume) may be appropriate, but start lower and increase as needed.
4. Click **Start** in REW, then play the corresponding MP4 file from the extracted files. For example, `1M_0_to_24000_48k_FL.mp4` for the front left speaker.
5. Repeat for all speakers you have.

HDMI audio passthrough may need to be enabled on your playback device. Make sure the correct speaker is playing the sweep.

<!-- Screenshot: images/rew-measurement.png -->

## 3. Level-align your measurements

1. Open the **All SPL** tab and select all speaker measurements.
2. Click **Actions**, select **1/1 smoothing**, then click **Apply smoothing**.
3. Click **Measurement actions** and select a speaker.
4. Adjust the **SPL offset** and click **Add offset to data** so that the response crosses **75 dB at 1 kHz**.
5. Repeat for every speaker.
6. Close the Measurement actions window, select **1/6 smoothing**, and click **Apply smoothing**.

This adjusts the measurement data in REW, not the speaker levels on the AVR.

<!-- Screenshot: images/rew-level-alignment.png -->

## 4. Average your speaker pairs

In the All SPL tab, select only FL and FR, then click **Actions → dB average**. Rename the resulting measurement **FLFR**.

Repeat for SL and SR (SLSR), surround backs, and each applicable pair of Atmos speakers. Individual speakers such as the center channel do not need to be averaged.

<!-- Screenshot: images/rew-speaker-average.png -->

## 5. Export your measurements from REW

Select the measurements needed for your Dirac speaker groups and click **Actions → Export as txt**.

| Setting | Value |
| --- | --- |
| Range | Use range of measurement |
| Resolution | Use resolution of measurement |
| Custom smoothing | 1/6 octave or Psychoacoustic |
| Number format | REW export format |
| File separation | Separate file for each measurement |
| File extension | .txt |
| Export units | SPL |
| Text delimiter | Space |
| Do not include comments or headers | Checked |
| Do not include phase | Checked |

<!-- Screenshot: images/rew-export.png -->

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
- **Treble transition:** Curved
- **Bass adjustments:** 0 dB for now

These are only starting points. Adjust them to your preference.

Click **Generate target curve** again and compare the original and shaped curves on the graph. Download the ZIP, extract it, and import the new curves into Dirac Live.

The graph stays visible while you edit. Click **Generate** to apply changes or **Reset shaping to neutral** to remove them.

Uploaded filenames are preserved in downloads. Everything runs locally in your browser. Nothing needs to be installed to use the tool. No biquad conversion or separate curve-combining tool is needed for this workflow.
