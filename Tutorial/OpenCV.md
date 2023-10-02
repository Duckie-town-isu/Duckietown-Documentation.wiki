### Installation
1. Make sure pip is installed
	`pip --version` or `pip3 --version`
2. make sure pip is up-to-date by running `pip install pip --upgrade`
3. Run `pip install opencv-python`

### Loading an image from storage
- https://docs.opencv.org/4.x/db/deb/tutorial_display_image.html
- **TODO: Write a script that loads an image from your computer. (Ideally, don't copy paste)**

### Loading the webcam
- https://www.geeksforgeeks.org/python-opencv-capture-video-from-camera/
- **TODO: Write a script that loads an image from your Webcam. (Ideally, don't copy paste)**

### Gaussian Blurring
![image](uploads/52a97d3e21b61dbcfa46b898becdc29c/image.png)
- Blur an image to reduce noise/detail. Like in the above picture, what if the texture of the table is "distracting" your algorithm or causing errant detections.
- [Blur method](https://www.geeksforgeeks.org/python-opencv-cv2-blur-method/)
- [Optional different blurring techniques](https://docs.opencv.org/4.x/d4/d13/tutorial_py_filtering.html#:~:text=Image%20blurring%20is%20achieved%20by,%2C%20edges%20from%20the%20image.)
- **TODO: Blur the feed from your camera**


### OpenCV colorspaces
- [Read this: Colors in Computer Vision](https://programmingdesignsystems.com/color/color-models-and-color-spaces/index.html#:~:text=HSV%20is%20a%20cylindrical%20color,on%20the%20RGB%20color%20circle.)
- [Read this: Why choose one over the other](https://stackoverflow.com/questions/17063042/why-do-we-convert-from-rgb-to-hsv)
- Since RGB gives you how much red, green and blue a pixel has, pure white will appear 100% red, blue and, green at the same time (which is HORRIBLE if you're trying to detect something that's a particular color). For example, if your camera detected any of the two following colors, it would signal it has seen green.
![image](uploads/226c0d8ada2d85a07425ebc2be5753f3/image.png)
![image](uploads/b6685b0e8b15898aa57f8e51f8237de8/image.png)
- The change in the color value of the pixel is also hard to gauge in RGB. This is especially useful when your lighting conditions change the appearance of a color.
- [Another explanation](https://medium.com/innovaccer-design/rgb-vs-hsb-vs-hsl-demystified-1992d7273d3a)
- [Optional Long explanation](https://www.filmscanner.info/en/Farbmodelle.html#:~:text=While%20the%20RGB%20colour%20model,compared%20easily%20with%20each%20other.)
- **TODO: Go through the OpenCV docs and find the method to convert into different color spaces**
- **TODO: Write a script that filters by a certain color**