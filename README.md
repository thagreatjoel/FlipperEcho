# Flipper Echo

**A Pocket-sized Wireless Device built from two ESP32 boards.**

I created Flipper echo because I want a small camera that I place anywhere I wanted like on a shelf, in a workshop, on a desk etc without requiring an app, a cloud account or a wifi password input on phone Its a type controller with a screen that talks to a camera module over ESPNOW, and together they do one thing well is that let you view take and browse photos from a small device in your pocket. In the second verions we are adding a rf system that can be more likly equal to flipper zero



---

# Getting Started
## Introduction

- **TFT_eSPI** (Change the User_Setup.h file according to your display.)
- **TJpg_Decoder**
- **Adafruit GFX Library**

### Board Configuration
- **Board:** ESP32
- **Arduino ESP32 Core:** `2.0.14` (i tested in this version)

## 2. Flash the Boards
### ESP32-CAM
1. Add the `CAM.ino` sketch to the Arduino IDE.
2. Plug the ESP32-CAM into an FTDI programmer.
3. Flash the board.

### ESP32-C3 Controller
1. Add the `SelfieCam.ino` sketch to the Arduino IDE.
2. Plug the ESP32-C3 into a computer via its USB port.
3. Flash the board.

### Power On
- Turn on both the ESP32 boards. Both are on **Wi-Fi channel 6**.


## 3. Initial Startup
1. The Controller boots and displays a Welcome screen.
2. Within the menu, click WiFi > Network and click ‘Connect’.
3. From the list of available networks, select your WiFi router.
4. Type in your WiFi password either:
- By using the on-screen keyboard; or
- Using the Serial Monitor function on the Arduino IDE (ensure that the Baud rate is 115200).
5. Verify that the CAM status is ONLINE.
6. The Controller will subsequently display:
```text
CONNECTED
```
Open a browser and view the camera web page. Ensure that it, too, is on the same network.
```text
http://:81/
```

After both boards are connected to your Wi-Fi, enter this URL in a web browser:
```text
http://:81/
```
### Endpoints
**URL Output**
- `/` HTML page containing photo thumbnails and remove links
- `/photo?p=/photo/photo_0001.jpg` Unprocessed JPEG image
- `/delete?p=/photo/photo_0001.jpg` Remove chosen image
- `/info` Text detailing Device Information
Device Information
The `/info` web page provides information such as:
- IP address
- SD card information
- Total number of photos
- Streaming information
- Heap memory size
- PSRAM information
- Total number of ESP-NOW packets received
Camera IP address discovery
The camera’s IP address can be seen on the CONTROLLER’s CONNECTED screen.
Enter this IP address in a web browser to view the gallery:
```text
http://:81/
```
For example:
```text
http://192.168.1.100:81/
```

## Screenshots

> *Photos of the actual build,*

<img width="550" height="300" alt="b47c9a9f-d45b-46bd-8d49-04bf7f10a51c" src="https://github.com/user-attachments/assets/d72a460f-8189-4e86-b12f-4960455b046a" />
<img width="400" height="300" alt="WhatsApp_Image_2026-10-02_at_7 46 18_PM" src="https://github.com/user-attachments/assets/09ed6f11-dbfa-49f0-9b25-4de982eca22b" />


---
