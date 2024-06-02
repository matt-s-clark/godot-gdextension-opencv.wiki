Version 0.2 

# Introduction
The long term objective of this extension is to make most of OpenCV accessible in GDScript. This documentation will hopefully guide you trough the decisions made to adapt the c++ library to Godot. It is useful to refer to the official OpenCV documentation here (https://docs.opencv.org/4.x/) for more information on image processing and more detailed descriptions of the available algorithms.
### General design decisions
* We added CV to the beginning of all classes to better separate from Godot's and your own functionality
* Methods that have OutputArrays are changed to return said arrays, similar to the python API
* CV's Points and size objects were substituted for Godot's vector2 for simplicity. Any method that receives or returns one of these types will receive or return a vector2 instead.
* The extension use a dictionary to enable the use of optional parameters and some overriding of functionality. The keys of this dictionary should be the same as the name of the inputs on the c++ reference rewritten to snake case. This reference will include them case by case.
* All constants will be accessible with the CVConsts class, enumerables should have the same name they have in the c++ reference. They are currently not separated by module.
# Examples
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
# API
## CVMat
This class wraps the cv::mat, the main class OpenCV uses to represent images. More information in (https://docs.opencv.org/4.x/d3/d63/classcv_1_1Mat.html#aa3e5a47585c9ef6a0842556739155e3e).
### int channels()
Returns the number of channels (colors) in the mat.
### int cols
Read only property, number of columns in the mat.
### void convert_to(int rtype)
Converts the type used to represent the elements in the mat.
### Variant get_at(int row, int col)
Returns the value at a specific point in a two dimensional matrix, similar to at() in the c++ reference
### Image get_image()
This is a helper method to convert a CVMat to a Godot.Image
### void multiply(Variant value)
Modifies the mat by multiplying it by an integer or float, it's equivalent to mat *= value. Remember to observe the current type of the mat since the result will be cast to this type.
### int rows;
Read only property, number of rows in the mat.
### void set_at(int row, int col, Variant value)
Sets the value at a specific point in a two dimensional matrix, similar to at() in the c++ reference.
### int type()
Returns an integer representing the current type of the mat, see CVConsts.MatType.
### static CVMat eye (int rows, int cols, int type)
Returns an identity matrix of the specified size and type.
### static CVMat ones (int rows, int cols, int type)
Returns an array of all 1's of the specified size and type.
### static CVMat zeros (int rows, int cols, int type)
Returns an array of all 0's of the specified size and type.
## CVCore
This class contains most of the main matrix manipulation methods. More information in (https://docs.opencv.org/4.x/d0/de1/group__core.html).
### static CVMat absdiff(CVMat mat1, CVMat mat2)
Returns the per-element absolute difference between two mats.
### static CVMat add(CVMat mat1, CVMat mat2, Dictionary additional_parameters)
Returns the per-element sum of two arrays value by value.
* Additional parameters: mask: CVMat, dtype: Int
### static CVMat add_weighted(CVMat src1, double alpha, CVMat src2, double beta, double gamma, Dictionary additional_parameters)
Returns the per-element weighted sum of two arrays.
* Additional parameters: dtype: Int
### static CVMat bitwise_and(CVMat mat1, CVMat mat2, Dictionary additional_parameters)
Returns the per-element bit-wise conjunction of two arrays.
* Additional parameters: mask: CVMat
### static CVMat bitwise_not(CVMat mat, Dictionary additional_parameters)
Returns a mat with every bit of the input inverted.
* Additional parameters: mask: CVMat
### static CVMat bitwise_or(CVMat mat1, CVMat mat2, Dictionary additional_parameters)
Returns the per-element bit-wise disjunction of two arrays
* Additional parameters: mask: CVMat
### static CVMat bitwise_xor(CVMat mat1, CVMat mat2, Dictionary additional_parameters)
Returns the per-element bit-wise "exclusive or" operation on two arrays
* Additional parameters: mask: CVMat
### static CVMat convert_fp16(CVMat mat)
Deprecated method for matrix conversion, see CVMat.convert_to.
### static CVMat dft(CVMat src, Dictionary additional_parameters)
Returns a forward or inverse Discrete Fourier transform of a mat.
* Additional parameters: flags: Int, non_zero_rows: Int
### static CVMat exp(CVMat mat)
Returns the exponent of every element.
### static int get_optimal_dft_size(int vecsize)
Returns the optimal DFT size for a given vector size.
### static CVMat hconcat(CVMat mat1, CVMat mat2)
Returns the horizontal concatenation of both matrices.
### static CVMat log(CVMat mat)
Returns a mat with the natural logarithm of every array element.
### static CVMat max(CVMat mat1, CVMat mat2)
Calculates per-element maximum of two arrays.
### static CVMat min(CVMat mat1, CVMat mat2)
Calculates per-element minimum of two arrays
### static CVMat normalize(CVMat src, Dictionary additional_parameters)
Normalizes the norm of the mat.
* Additional parameters: alpha: Float, beta: Float, norm_type: Int, dtype: Int, mask: CVMat
### static CVMat subtract(CVMat mat1, CVMat mat2, Dictionary additional_parameters)
Returns the subtraction of two arrays value by value.
* Additional parameters: mask: CVMat, dtype: Int
### static CVMat sqrt(CVMat mat)
Returns the per-element square root of the input matrix.
### static CVMat transpose(CVMat mat)
Returns the transpose of the input matrix.
### static CVMat vconcat(CVMat mat1, CVMat mat2)
Returns the vertical concatenation of both matrices.
## CVImgCodecs
Used to read and write image files. More information in (https://docs.opencv.org/4.x/d4/da8/group__imgcodecs.html).
### static CVMat imread(String filename, Dictionary additional_parameters)
Returns a mat with the image at the specified path. See CVConsts.ImreadModes for configuration options.
* Additional parameters: flags: Int
## CVVideoCapture
Used to read video files and camera streams. More information in (https://docs.opencv.org/4.x/d8/dfe/classcv_1_1VideoCapture.html).
### float get(int propId)
Returns the value of an specific property. See CVConsts.VideoCaptureProperties.
### String getBackendName()
Returns used backend API name.
### bool getExceptionMode()
Returns true if exception mode is active
### bool grab()
Grabs the next frame from video capture device, returns true in case of success. You can use retrieve to get the mat.
### bool is_opened()
Returns true if video capturing has been initialized correctly.
### void open(Variant source, int api_preference, Variant parameters)
Opens a video file or a capturing device or an IP video stream for video capturing if a string is passed or a camera if it's integer index is passed. Parameters should be either null or an array of integers. Parameters are sent as pairs of numbers according to this (https://docs.opencv.org/4.x/d4/d15/group__videoio__flags__base.html#gaeb8dd9c89c10a5c63c139bf7c4f5704d)
### CVMat read()
Returns the current frame of the video capture as a mat.
### void release()
Closes video file or capturing device.
### CVMat retrieve(Dictionary additional_parameters)
Returns the grabbed video frame, should be used in conjunction with grab.
* Additional parameters: flag : Int
### bool set(int propId, float value)
Sets the value of an specific property. See CVConsts.VideoCaptureProperties.
### void setExceptionMode(bool enable)
Switches exceptions mode.
## CVImgProc
Module responsible for image filtering, color space conversion, histogram analysis, basic mat drawing and other matrix manipulation options. More information in (https://docs.opencv.org/4.x/d7/dbd/group__imgproc.html).
### static CVMat adaptive_threshold(CVMat src, float maxValue, int adaptiveMethod, int thresholdType,  int blockSize, float C)
Applies an adaptive threshold to a mat.
### static CVMat bilateral_filter(CVMat src, int d, double sigmaColor, double sigmaSpace, Dictionary additional_parameters)
Applies the bilateral filter to an image. It's excellent for removal of noise without losing edge sharpness, but may be very computational expensive.
* Additional parameters: border_type: Int
### static CVMat blur(CVMat src, Vector2 ksize, Dictionary additional_parameters)
Blurs an image using the normalized box filter.
* Additional parameters: border_type: Int, anchor: Vector2
### static CVMat cvt_color(CVMat src, int code, Dictionary additional_parameters)
Converts an image from one color space to another.
* Additional parameters: dst_cn: Int
### static CVMat dilate(CVMat src, CVMat kernel, Dictionary additional_parameters)
Dilates an image by using a specific structuring element.
* Additional parameters: border_type: Int, interactions: Int, anchor: Vector2, border_value: Vector2
### static CVMat equalize_hist(CVMat src)
Equalizes the histogram of a grayscale image.
### static CVMat erode(CVMat src, CVMat kernel, Dictionary additional_parameters)
Erodes an image by using a specific structuring element.
* Additional parameters: border_type: Int, interactions: Int, anchor: Vector2, border_value: Vector2
### static CVMat filter2D(CVMat src, int ddepth, CVMat kernel, Dictionary additional_parameters)
Convolves an image with the kernel.
* Additional parameters: anchor: Vector2, delta: Float, border_type: Int
### static CVMat gaussian_blur(CVMat src, Vector2 ksize, float sigmaX, Dictionary additional_parameters)
Blurs an image using a Gaussian filter.
* Additional parameters: sigma_y: Float, border_type: Int
### static CVMat get_gabor_kernel(Vector2 ksize, float sigma, float theta, float lambd, float gamma, Dictionary additional_parameters)
Returns Gabor filter coefficients.
* Additional parameters: ktype: Int, psi: Float
### static CVMat get_gaussian_kernel(int ksize, float sigma, Dictionary additional_parameters)
Returns Gaussian filter coefficients.
* Additional parameters: ktype: Int
### static CVMat get_structuring_element(int shape, Vector2 ksize, Dictionary additional_parameters)
Returns a structuring element of the specified size and shape for morphological operations.
* Additional parameters: anchor: Vector2
### static CVMat laplacian(CVMat src, int ddepth, Dictionary additional_parameters)
Calculates the Laplacian of an image.
* Additional parameters: ksize: Int, border_type: Int, scale: Float, delta: Float
### static CVMat median_blur(CVMat src, int ksize)
Blurs an image using the median filter.
### static CVMat morphology_ex(CVMat src, int op, CVMat kernel, Dictionary additional_parameters)
Performs advanced morphological transformations.
* Additional parameters: border_type: Int, interactions: Int, anchor: Vector2, border_value: Vector2
### static void rectangle(CVMat img, Dictionary additional_parameters)
Draws a simple, thick, or filled up-right rectangle. You should either pass a Rect or two points to call the method correctly.
* Additional parameters: rec: CVRect, pt1: Vector2, pt2: Vector2, color: Color, thickness: Int, line_type: Int, shift: Int
### static CVMat sobel(CVMat src, int ddepth, int dx, int dy, Dictionary additional_parameters)
Calculates the first, second, third, or mixed image derivatives using an extended Sobel operator.
* Additional parameters: ksize: Int, border_type: Int, scale: Float, delta: Float
### static CVMat threshold(CVMat src, float thresh, float maxval, int type)
Applies a fixed-level threshold to each array element.
## CVCascadeClassifier
Class used to load and apply a resizable feature detector based on shape. More information in (https://docs.opencv.org/4.x/de/d37/group__objdetect__cascade__classifier.html).
### Dictionary detect_multi_scale(CVMat image, Dictionary additional_parameters)
Detects objects of different sizes in the input image. Returns a dictionary with the following keys: objects – Array of CVRects, num_detections (Only when output_reject_levels is false) – Array of integers, reject_levels (Only when output_reject_levels is true) – Array of Integers, level_weights (Only when output_reject_levels is true) – Array of floats.
* Additional parameters: scale_factor:Float, min_neighbors: Int, flags: Int, min_size: Vector2, max_size: Vector2, output_reject_levels: Bool
### bool empty()
Returns false if the classifier has been loaded.
### int get_feature_type()
### bool load(String filename)
Loads a classifier from a file.
## CVRect
Type used to represent rectangular regions. More information in (https://docs.opencv.org/4.x/dc/d84/group__core__basic.html).
### Variant area() 
Returns the area of the rect.
### Vector2 br()
Returns the bottom right position of the rect.
### bool contains(Vector2 point)
Checks whether the rectangle contains the point.
### bool empty()
True if empty.
### Variant height
Height of the rectangle.
### Variant width
Width of the rectangle.
### Variant x
X coordinate of the top-left corner.
### Variant y
Y coordinate of the top-left corner.
### void set_values(Variant x, Variant y, Variant width, Variant height)
Helper method used to quickly set rect values.
### Vector2 tl()
Returns the top left position of the rect.
