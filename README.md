# EX-8-RECORD-THRESHOLDING
# Image Segmentation Using Thresholding Techniques in OpenCV
## NAME : KAVINAYA V
## REGISTER NUMBER : 212225230133
## Aim

To segment an image using Global Thresholding, Adaptive Thresholding, and Otsu's Thresholding techniques using Python and OpenCV.

The program performs the following operations:

- Global Thresholding
- Adaptive Thresholding
- Otsu's Thresholding

## Software Used

- Anaconda – Python 3.7
- Jupyter Notebook / VS Code
- OpenCV (cv2)
- NumPy
- Matplotlib

## Algorithm

### Step 1:

Import the required libraries: OpenCV, NumPy, and Matplotlib.

### Step 2:

Load the input image using OpenCV.

### Step 3:

Convert the input image into grayscale format.

### Step 4: Global Thresholding

- Select a fixed threshold value.
- Apply thresholding to separate foreground and background pixels.
- Display the thresholded image.

### Step 5: Adaptive Thresholding

- Compute threshold values for small regions of the image.
- Apply Adaptive Mean Thresholding.
- Apply Adaptive Gaussian Thresholding.
- Display the segmented images.

### Step 6: Otsu's Thresholding

- Automatically determine the optimal threshold value.
- Apply Otsu's thresholding technique.
- Display the segmented image.

### Step 7:

Compare the results obtained from Global, Adaptive, and Otsu's thresholding methods.

## Program

## Developed By

**Name:** ____________________________

**Register No:** ______________________

## Output

### Original  Image
<img width="360" height="307" alt="Screenshot 2026-11-30 120527" src="https://github.com/user-attachments/assets/6d4e2a75-cbd9-4a0c-b3ca-284856ec7963" />

- The grayscale version of the input image is displayed.
- Serves as the input for thresholding operations.

### Global Thresholding
<img width="440" height="338" alt="Screenshot 2026-11-30 120740" src="https://github.com/user-attachments/assets/3ac58f4d-2e84-4e76-b374-77adc958956b" />

- Original image is displayed.
- Thresholded image is displayed.
- A fixed threshold value is used for segmentation.
- Pixels are classified as foreground or background.

### Adaptive Thresholding
<img width="435" height="340" alt="Screenshot 2026-11-30 120746" src="https://github.com/user-attachments/assets/f31e4765-71be-4549-8dd3-d0c7424e085e" />

- Original image is displayed.
- Adaptive Mean Thresholded image is displayed.
- Adaptive Gaussian Thresholded image is displayed.
- Threshold values vary across different regions of the image.
- Suitable for images with uneven illumination.

### Otsu's Thresholding
<img width="432" height="333" alt="Screenshot 2026-11-30 120751" src="https://github.com/user-attachments/assets/0a0c2961-a372-4fad-a594-a65e1bf2b03d" />

- Original image is displayed.
- Otsu segmented image is displayed.
- Optimal threshold value is calculated automatically.
- Produces improved segmentation for bimodal histograms.


## Result

Thus, image segmentation is successfully performed using **Global Thresholding, Adaptive Thresholding, and Otsu's Thresholding** techniques in OpenCV. 
