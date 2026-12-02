# Image Capture and Video Processing Using OpenCV

## Aim

To capture an image from a webcam and perform the following operations
using OpenCV:

1.  Capture and save an image as a JPG file.
2.  Display a frame from the original video.
3.  Resize and display the frame.
4.  Rotate and display the frame by 90° clockwise.

## Software Used

-   Python 3
-   Jupyter Notebook / VS Code
-   OpenCV (`cv2`)
-   Matplotlib

## Algorithm

1.  Import the required libraries.
2.  Initialize the webcam using `cv2.VideoCapture(0)`.
3.  Capture a frame and save it as a JPG file using `cv2.imwrite()`.
4.  Capture frames from the webcam and display the original frame.
5.  Resize the frame using `cv2.resize()` and display it.
6.  Rotate the frame using `cv2.rotate()` and display it.
7.  Release the webcam using `cap.release()`.

## Program

``` python
import cv2
import matplotlib.pyplot as plt
import time

# i) Capture image as JPG

cap = cv2.VideoCapture(0)
ret, frame = cap.read()
cap.release()

if ret:
    cv2.imwrite("captured_frame.jpg", frame)

    plt.imshow(cv2.cvtColor(frame, cv2.COLOR_BGR2RGB))
    plt.title("Captured Image")
    plt.axis("off")
    plt.show()


# ii) Display original video

cap = cv2.VideoCapture(0)

for i in range(50):
    ret, frame = cap.read()
    if not ret:
        break
    time.sleep(0.05)

cap.release()

if ret:
    plt.imshow(cv2.cvtColor(frame, cv2.COLOR_BGR2RGB))
    plt.title("Original Video")
    plt.axis("off")
    plt.show()


# iii) Resize video

resized = cv2.resize(frame, (100, 150))

plt.imshow(cv2.cvtColor(resized, cv2.COLOR_BGR2RGB))
plt.title("Resized Video")
plt.axis("off")
plt.show()


# iv) Rotate video

rotated = cv2.rotate(frame, cv2.ROTATE_90_CLOCKWISE)

plt.imshow(cv2.cvtColor(rotated, cv2.COLOR_BGR2RGB))
plt.title("Rotated Video")
plt.axis("off")
plt.show()
```

## Output

<img width="478" height="651" alt="image" src="https://github.com/user-attachments/assets/afe959d7-cb23-46c3-974b-1388fba544d0" />
<img width="313" height="696" alt="image" src="https://github.com/user-attachments/assets/7349f594-db82-4df4-b367-13cdf6460e28" />


## Result

Thus, an image was successfully captured and saved as a JPG file. The
original, resized, and rotated frames were displayed using OpenCV and
Matplotlib.
