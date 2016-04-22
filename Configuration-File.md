### What should be configurable?

* zFrame registration algorithm (class) to use
* expected SeriesDescription value for z-frame, cover prostate, needle confirmation images
* maximum rating score
* default color file
* default json input/output file

### Configuration File Structure
```
[ZFrame Registration]
class: OpenSourceZFrameRegistration

[Series Descriptions]
COVER_PROSTATE: COVER PROSTATE
COVER_TEMPLATE: COVER TEMPLATE
NEEDLE_IMAGE: GUIDANCE

[Rating]
Maximum_Score: 5

[Color File]
filename: mpReviewColors.csv
```