# Exp-9- Record-IMPLEMENTATION OF EROSION AND DILATION
# Reg.No:212223240134
# Name: RAJA GOPAL V
# Implementation-of-Erosion-and-Dilation
## Aim
To implement Erosion and Dilation using Python and OpenCV.
## Software Required
1. Anaconda - Python 3.7
2. OpenCV
### Algorithm:
#### Step1:<br>
Import the necessary pacakages

#### Step2:<br>
Create the text using cv2.putText

#### Step3:<br>
Create the structuring element

#### Step4:<br>
Erode the image


#### Step5: <br>
Dilate the Image

 
## Program:

````
import cv2
import numpy as np
import matplotlib.pyplot as plt
````

````
def load_img():
    img = np.zeros((600, 600), dtype='uint8')   
    font = cv2.FONT_HERSHEY_SIMPLEX             
    cv2.putText(img, 'RAJA', (150, 300), font, 2, (255), 5, cv2.LINE_AA)
    return img
````

````
def display_img(img):
    plt.title("Image")
    plt.imshow(img)
    plt.axis('off')
    plt.show()
````
````
img = load_img()
display_img(img)
kernel = np.ones((6, 7), np.uint8)
````

````
eroded_image = cv2.erode(img, kernel, iterations=1)
plt.imshow(cv2.cvtColor(eroded_image, cv2.COLOR_BGR2RGB)) 
plt.title("Eroded Image")
plt.axis('off')
````
```
dilated_image = cv2.dilate(img, kernel, iterations=1)
plt.imshow(cv2.cvtColor(dilated_image, cv2.COLOR_BGR2RGB))
plt.title("Dilated Image")
plt.axis('off')
```


## Output:

### Display the input Image

<img width="424" height="423" alt="image" src="https://github.com/user-attachments/assets/9e5150a2-a34b-4035-95a6-b8518ddaa964" />



### Display the Eroded Image

<img width="442" height="408" alt="image" src="https://github.com/user-attachments/assets/325e13e8-18a6-4fdc-a6b6-13c0f2840960" />


### Display the Dilated Image

<img width="400" height="415" alt="image" src="https://github.com/user-attachments/assets/43ba43bf-4400-454a-b0aa-bbe7e73a247b" />


## Result
Thus the generated text image is eroded and dilated using python and OpenCV.
