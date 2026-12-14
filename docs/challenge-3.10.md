# Challenge 3.10: SPM tip degradation detection

Lead: Mohtadin Hashemi, Auburn University.
Everything here comes from the docs and scoring code in the participant package, read on 2026-12-14.
Nothing in the package has been run yet.

## Task

Scan lines of an AFM image arrive one at a time, trace and retrace.
After each line the detector returns the probability that the tip has degraded, and a probability for each of five classes.
It may never use a later line.
After the last line it may also return the tip radius per line and an estimate of the true surface.

```python
detector = Detector(scan_info)                                  # new for every scan
p_deg, class_probs = detector.step(y, row_trace, row_retrace)   # y = 0 .. 1023
outputs = detector.finalize()                                   # optional
```

`scan_info` includes the pixel size, the nominal tip (2 nm radius, 15° half-angle) and the sample category.

| Class | What happens at the onset line |
|---|---|
| 0 clean | nothing |
| 1 gradual blunting | the radius grows line by line to 10 to 35 nm |
| 2 abrupt fracture | the radius jumps to 10 to 40 nm, or the apex turns flat, or both |
| 3 double tip | a second apex appears |
| 4 debris pickup | one of ten fixed debris shapes sticks to the tip |

The onset is always between lines 103 and 921, and the damage stays until the end of the scan.

## Data

- 150 training and 50 validation scans with labels, balanced over the classes, half at 1 nm and half at 5 nm per pixel, 1024 x 1024.
- 50 test scans in a separate blind-test package, which we do not have yet.
- The simulator that made them (`code/simulator/`).
  Of the training scans, 132 use its own analytic surfaces, 8 come from SimuScan and 10 are measured surfaces.
  The tip is simulated in all of them.
- The true surfaces and tip shapes of the 200 scans are not in the package, only their labels and parameters.
  Scans we simulate ourselves come with both.

Training on extra simulated scans is neither allowed nor forbidden in the docs.

Download (1.68 GB): <https://auburn.box.com/shared/static/zx0ykai4grtyyp7w9atx21nwoxdhcuyn.zip>
SHA-256: `962f873abf9696b8af63c8aa5ceef7ff21cec3f2430fc8281c564f350a977fd8`

## Scoring

1. **Delay (primary):** mean and median number of lines from the onset to the first line with `p_deg` at or above a threshold.
   A miss and a trigger before the onset both cost all lines left after the onset.
2. **False alarms:** the threshold is set so that at most 5 % of the 40 clean training and validation scans trigger, which is two scans.
3. **Class:** macro-F1 over the five classes, read on the last line.
   A scan that never triggers counts as clean.
4. **Reconstruction:** error of the tip radius (classes 1 and 2 only) and of the surface, after the onset.

A few double tips never change the image visibly and still count as misses.

## The baseline to beat

It estimates the apparent tip radius per line and compares it with earlier lines of the same scan.
On the 40 degraded validation scans, from the package's `NOTE_evaluation_harness.md`:

| | Detected | Mean delay | Median delay | False alarms | Macro-F1 |
|---|---|---|---|---|---|
| Never triggers | 0 | 429.2 | 384.0 | 0 % | 0.067 |
| Baseline, threshold from validation | 2 | 408.8 | 357.5 | 0 % | 0.102 |
| Baseline, threshold from training | 16 | 283.2 | 184.0 | 10 %, above the limit | 0.251 |

The misses make up most of the delay, so catching more scans is worth more than reacting a few lines sooner.
According to the note, it misses double tips, sees nothing on smooth surfaces, and gives false alarms when the sample itself gets smoother down the image.
