
Pre-requisites:
- Writing your own Publisher and Subscriber
- Using OpenCV to detect a certain color throughout the image

### OpenCV Image type

Depending on what Color scheme you use, OpenCV stores images using a 2D array with 3 or 4 values. Some popular ones are
- BGR
- BGRA (Alpha is the transparency/opacity where 0=invisible 255=transparent)
- HDV
- HSL

### ROS Image type
- ROS (atleast Duckietown ROS) transfers images on a topic called /\<DUCK\>/camera_node/image/compressed
- The msg type is sensor_msgs/CompressedImage defined as such
	- Header 
		- frame_id should be optical frame of camera  
		- origin of frame should be optical center of camera  
		- +x should point to the right in the image  
		- +y should point down in the image  
		- +z should point into to plane of the image string format        
	- String Format
		- Specifies the format of the data  
		- Acceptable values:  jpeg, png  uint8[] data Compressed image buffer
	- uint8[] data
		- The actual image

### Solution?
Glad you asked
**[CV_BRIDGE](http://wiki.ros.org/cv_bridge/Tutorials/ConvertingBetweenROSImagesAndOpenCVImagesPython)**

**TODO**: Write a node that takes an image from the image/compressed topic, DOES whatever you want with it and publish it onto a topic you choose. You should then be able to see it in rqt_image_view