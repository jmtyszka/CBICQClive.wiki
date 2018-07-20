## A Workflow for Artifact Detection at the Console
This workflow is designed for Siemens Syngo consoles from VB17A onwards.

### T1w and T2w Structural Images
1. Open the file browser and locate the structural image to check.
2. Open the structural image in the 3D Viewer application tab.
3. Adjust the image intensity window so that noise and artifacts in the air space around the head are visible. Signal from the head and brain should be completely white.

Notes: Be aware of whether you're looking at an image that has been bias corrected. Bias correction attempts to force the same tissue to have the same image intensity throughout the whole image volume, effectively removing the reception profile of the head coil. Both signal and noise in a specific part of the image will be scaled equally, so for areas where signal is low, such as the chin, bias correction will cause the airspace surrounding the chin to appear to have a much higher intensity than expected.
