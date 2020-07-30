# QC US Module
**This module is deprecated. Please migrate to US_AirReverberations2 when it is released.**

## Summary
The QC module for Ultra Sound analyses the pattern of reverberations in air. Analysis is done in two parts: a sensitivity analysis and a uniformity analysis. The results of the QC are strongly dependent on the probe and the acquisition protocol used.

## Status
This module is deprecated. Please migrate to US_AirReverberations2 when it is released.


## Dependencies
### Packages (apt/yum)

* tesseract-ocr
* tesseract-ocr-eng

### Packages (pip)

* pyocr

## Acquisition protocol
US machines have many different applications (acquisition protocols, or presets) and a user is used to change many settings to optimize the displayed image. For QC it is vital that all image acquisition parameters are constant between QC acquisitions. 

The exact choice for the acquisition parameters should not matter too much, but since the objective is to detect flaws, it is recommended to pick settings that do not try to enhance an image.

As a guideline, the QC acquisition protocol can be build as follows. Notice that each probe should have its own QC protocol.

1. Choose the most used preset for the probe; e.g. for C5-1 pick the Generic Abdomen preset.
2. Choose a Linear LUT; e.g. for Philips this is M3.
3. Choose full sector width (all crystals should be used)
4. Switch off all fancy settings like Harmonics, XRes, SonoCT, AutoQuality etc. This is important, as using Harmonics will general result in nicer images, it will also confound small faults in the probe.
5. Switch off persistence
6. Prefer the Res(olution) setting over the Gen(eric) and Pen(etration).
7. Prefer Resolution over Speed
8. Pick a power of 0 dB
9. Do not use color maps (Chroma)
10. Pick a zoom that is as large as possible, but it should not result in a any objects or annotations to overlap the reverberation pattern.
11. Choose a fixed dynamic range (sometimes called compression) ; e.g. 55 for Philips.
12. Choose a gain that does just not result in clipping of high intensities. Note this gain, because it will be one of the few remaining user variables.
13. Store the above settings to a new preset, so each QC acquisition uses those settings.

As it it common practice to exchange probes between machines, mark the probes so that each time a QC acquisition is performed with a probe, it is used with the same machine.

Before making a QC acquisition, make sure that:

1. The particular probe is connected to the same machine as before.
2. The probe is properly connected, and the lens is clean.
3. All TGC settings are set to neutral.
4. The correct QC protocol is selected.
5. The correct Gain is selected.

## Selector
### input data
The analysis module expects a dicom_instance.

### config
Several config.json files for analysis at dicom_instance level are provided. Most configs are for Philips machines. Generally each probe for a specific machine has its own config and its own selector.

The config describes four different actions for the module:

* **acqdatetime** Extracts the correct data/time for the analysed dicom file. Does not take any parameters.
* **header_series** Extracts several tags from the analysed dicom file, that can be used to validate if the correct acquisition protocol has been used. The only parameter is "auto_suffix".
* **ocr_series** Extracts textual regions from the image and uses OCR for analysis. Very useful because mostly the interesting acquisition settings are not stored in dicom tags. Several parameters to mark different parts of the image for OCR.
* **qc_series** The actual image analysis. The parameters for this action mostly tune the correct part of image to be analysed (e.g. what part of the reverberation pattern to use for uniformity and sensitivity analysis, and also a bounding box for the reverberation pattern can be defined if automatic detection fails).

### meta
Because the acquisition protocol is not fixed for all machines, there are no generic action limits defined for the different actions. Probably some profile measures calculated in the **qc_series** might be stable enough to define generic action limits.

### rules
The choice of selection rules depends on the machine and how the data from the machine is transported to the WAD-QC server. If available, useful tags can be RemoteAET, StationName, PatientName, DeviceSerialNumber, TransducerData.

## Analysis
The workflow of the analysis module is:

1. Segment the air reverberation pattern from the image.
2. Straighten the reverberation pattern if a curved probe was used.
3. Sensitivity analysis (vertical): find the penetration depth as the depth where the signal drops below the noise level.
4. Uniformity analysis (horizontal): analyse local differences mean intensity.

### Segment air reverberation pattern
Using a connected components analysis, the air reverberation pattern is selected. 

If the acquisition protocol is wrong this can fail. For example the wrong power or gain might result clipping of pixel values, so that either an area with noise is identified as part of the reverberation pattern, or rings of the reverberation pattern are no longer connected. Also the wrong zoom level can result annotations to overlap the reverberation pattern.

### Straightening the curve
A circle is fitted through the top part of the reverberation pattern. If a good fit is found, the results are used to straighten the image; a bad fit is interpreted as if a linear probe was used. 

The acquisition protocol should be such that the top part of the reverberation pattern is well described; if needed a number of lines to skip can be defined in the config.

### Sensitivity analysis
Only the middle 50% (i.e. ignoring the left and right side) of the straightened reverberation pattern is analysed. The median for each line is used to build a vertical profile. The noise is identified from the last couple of lines of the reverberation pattern. Starting from the bottom, the first point where the vertical profile rises above the noise level is identified as the "penetration depth". The term penetration depth is used here in analogy with phantom measurements only, and does not indicate that the ultrasound signal really reaches a certain depth in air.

A wrong acquisition protocol could result in the wrong part of the image used for determining the noise.

### Uniformity analysis
Depending on the config a certain part of the reverberation pattern is used for uniformity analysis. Sensible choices for the vertical range are 10%-90% of the penetration depth, or starting end stopping at a fixed distance in mm. A horizontal profile is build by averaging the selected image part in the vertical direction and normalizing on the median value of the found profile.

The shape of the horizontal profile is analyzed (covariance, skewness, kurtosis) for the full width of the profile, but also restricted to 10%-90% and 30%-70%. In addition some figures of merit are calculated for the parts 0%-10%, 10%-30%, 30%-70%, 70%-90%, 90%-100%.


## Results
From testing on several hundreds of dicom files of combinations of Philips machines and probes, it looks like the following measures are most sensitive for fault detection:

### Covariance
Most sensitive measure for correctness of protocol (gain, etc.)

### Skewness
Most sensitive for isolated dark and bright lines. Proposed action limits -2 to 2 for 0%-100% and -1.5 to 1.5 for other regions.

## Kurtosis
Most sensitive changes towards the edges of the pattern, like a concave or convex appearance.

## OCR_Gain
If properly protocolised, the Gain and TGC settings are the only user variables. The TGC is not yet analysed in this module, but the Gain can be found by OCR.