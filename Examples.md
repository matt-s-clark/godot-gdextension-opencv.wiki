## Video Capture
This is a simple reproduction of the camera feed, you can use the open button to restart the video capture and the release to stop it. This example is a nice start if you wish to process live video.
## Core
This scene have four live feeds, it will get a comparison frame at the start and the current frame to show some of the core array operations. You can reset the comparison frame with the "Reset comparison" button. From left to right and top to bottom they show:
1. Current frame transposed
2. The bitwise and operator between the comparison frame and the current frame
3.  The current frame subtracted from the comparison frame
4.  The max between the current frame and the comparison frame
## Cascade classifier
This scene searches for an object based on the pre-trained XML file it loads on ready. It will draw a box around the detected object.
Threshold and Morphology
This scene have four live feeds used to show thresholding and morphological operations. The video is converted to gray scale, binarized with thresholding and modified with morphological operations. You can change the threshold type, the threshold value in case it's not adaptative, and the size of the kernels used in the morphological operations. From left to right and top to bottom they show:
1. Current frame
2. Threshold
3. Morphological closing
4. Morphological gradient
## Noise Filtering
This scene have four live feeds used to show different options for filtering noise. You can change the "force" of the bilateral filter, the size of the kernels for the gaussian and median blur. From left to right and top to bottom they show:
1. Current frame
2. Median blur
3. Gaussian blur
4. Bilateral filter