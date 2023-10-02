# Detecting and Following a Box Using a Duckiebot

## First on Your Local Machine

* Install OpenCV if you haven't already.
* create a python script
* open the webcam using opencv and display the frames
* Convert to HSV
* Threshold each image for the color of the box 
  * May need to add erosion and dilation operations to remove small noise
  * Spend time fine tuning the thresholding to try and only detect the box
* Calculate the x and y coordinate of the box by finding the center of mass or moments of the image 

  [(https://learnopencv.com/find-center-of-blob-centroid-using-opencv-cpp-python/](https://learnopencv.com/find-center-of-blob-centroid-using-opencv-cpp-python/)[)](https://learnopencv.com/find-center-of-blob-centroid-using-opencv-cpp-python/))
* Turn this all into a function that takes in an opencv RGB image and returns the x and y image coordinates of the box within the image

# In a Duckietown Environment