Welcome to the SystemOnChip_Xilinx_Zynq wiki!
# Python + OpenCV in Computer Vision
## Image Processing
### Sobel Example
使用的範例圖片 : 
![](https://i.imgur.com/FBgcQ1L.jpg)

```python=
# -*- coding: UTF-8 -*-
import cv2
import numpy as np
import io
from matplotlib import pyplot as plt

img = cv2.imread("lane1.jpg",0)
gx = cv2.Sobel(img,cv2.CV_32F,1,0,ksize = 1)
gy = cv2.Sobel(img,cv2.CV_32F,0,1,ksize = 1)

absX = cv2.convertScaleAbs(gx)   
absY = cv2.convertScaleAbs(gy)  
  
dst = cv2.addWeighted(absX,1,absY,1,0) 

cv2.imshow("absX", absX)  
cv2.imshow("absY", absY)  
cv2.imshow("Result", dst)  

cv2.waitKey(0)  
cv2.destroyAllWindows()  
```
結果圖 : 
![](https://i.imgur.com/p1hAksF.png)
![](https://i.imgur.com/3qWJGOO.png)
![](https://i.imgur.com/4FyIEmc.png)
### Erosion、Dilation Example
```python=
# -*- coding: UTF-8 -*-
import cv2
import numpy as np
import io
import my_lib
from matplotlib import pyplot as plt

img_color = cv2.imread("lane1.jpg")
img = cv2.imread("lane1.jpg",0)
gx = cv2.Sobel(img,cv2.CV_32F,1,0,ksize = 1)
gy = cv2.Sobel(img,cv2.CV_32F,0,1,ksize = 1)
absX = cv2.convertScaleAbs(gx)   
absY = cv2.convertScaleAbs(gy)  
dst = cv2.addWeighted(absX,1,absY,1,0)  
tv = np.zeros((dst.shape[0],dst.shape[1]),np.uint8)

print dst.shape

# Two Value Transform
for y in range(0,dst.shape[0],1):
	for x in range(0,dst.shape[1],1):
		if dst[y][x] >= 100:
			tv[y][x] = 255
		else:
			tv[y][x] = 0
            
kernel = np.ones((5,5),np.uint8)
dilation = cv2.dilate(tv,kernel,iterations = 1)
cv2.imshow("dilation Image",dilation)

kernel = np.ones((6,6),np.uint8)
erosion = cv2.erode(dilation,kernel,iterations = 1)
cv2.imshow("erosion Image",erosion)
cv2.waitKey(0)  
cv2.destroyAllWindows()  
```
