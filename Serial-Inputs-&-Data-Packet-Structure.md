<a name="readme-top"></a>

# About the eteeDongle Serial Communication

Data received from an eteeDongle can be either an etee data packet or lines of text written as a response to a user command or a hardware/firmware event. 

A data packet ends with a sequence `0xFFFF`, while lines of text end with `\r\n`. These sequences should be used as delimiters when reading data from an etee serial device.

The user can communicate with the eteeControllers through commands. An example of etee commands is starting and stopping data streams.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

# etee Packet Elements

Each etee packet corresponds to one reading of data from left or right eteeController. One packet of data is `25 bytes` long in total. This includes 23 bytes for eteeController data and 2 delimiter bytes at the end of the packet. The packet delimiter is the sequence `x0FFFF`. A data packet contains tactile data and device state information.

The following list describes the etee packet with parts grouped logically. The table below shows how and where the data appears in the packet.

## 1. Tactile Data

<p align="center">
  <img width="700" src="https://github.com/eteeXR/etee-Python-API/blob/main/img/etee-controller-sensors.jpg">
  <br/>
  <em>Tactile and sensing data from the eteeController.</em>
</p>

### 1.1. Finger data

> For each of thumb, index, middle, ring, pinky:
> * **{finger}_pull (uint)** – First analog range corresponding to softer pressure of a finger, usually indicative of finger flexion.
> * **{finger}_force (uint)** – Second analog range corresponding to harder pressure of a finger, usually indicating finger squeeze.
> * **{finger}_touched (bool)** – Boolean indicating a light touch of a finger on the eteeController.
> * **{finger}_clicked (bool)** – Boolean indicating a harder press of a finger on the eteeController.

### 1.2. Trackpad:

> * **trackpad_x (uint)** – X (horizontal) coordinate of the estimated thumb position on a trackpad.
> * **trackpad_y (uint)** – Y (vertical) coordinate of the estimated thumb position on a trackpad.
> * **trackpad_pull (uint)** – First analog pressure value corresponding to light pressure of a thumb on the trackpad.
> * **trackpad_force (uint)** – Second analog pressure value corresponding to hard press of a thumb on the trackpad.
> * **trackpad_touched (bool)** – Boolean indicating a light touch of a thumb on the trackpad.
> * **trackpad_clicked (bool)** – Boolean indicating a harder press of a thumb on the trackpad.

### 1.3. Slider (Integrated under the LED light):

> * **slider_value (uint)** – Y (vertical) coordinate of the estimated touch position on the slider.
> * **slider_touched (bool)** – Boolean indicating that the slider (any part) was touched.
> * **slider_up_touched (bool)** – Boolean indicating that the upper part of the slider was touched.
> * **slider_down_touched (bool)** – Boolean indicating that the lower part of the slider was touched.

### 1.4. Tracker:

> * **tracker_on (bool)** – Boolean indicating that a tracker is connected to the eteeController.
> * **proximity_value (uint)** – Analog value corresponding to proximity to the tracker’s sensor.
> * **proximity_touched (bool)** – Boolean indicating that a tracker’s proximity sensor is at touch level.
> * **proximity_clicked (bool)** – Boolean indicating that a tracker’s proximity sensor is at click level.

## 2. Gestures

<p align="center">
  <img width="700" src="https://github.com/eteeXR/etee-Python-API/blob/main/img/etee-gestures.jpg">
  <br/>
  <em>Main eteeController gestures.</em>
</p>

For more detail information on how to perform the different gestures in VR, check our [etee Gestures video](https://www.youtube.com/watch?v=yiTW1JCy3Yk).
<br/>
<a href="https://www.youtube.com/watch?v=yiTW1JCy3Yk">
  <img src="https://img.shields.io/badge/video-Gesture based eteeController SteamVR-red"
  alt="Gesture based eteeController SteamVR">
</a>

### 2.1. Grip Gesture
> Gesture triggered when squeezing all fingers around the eteeController. A grip gesture is defined by:
> * **grip_pull (uint)** – First analog pressure range corresponding to light grip.
> * **grip_force (uint)** – Second analog pressure range corresponding to hard grip.
> * **grip_touched (bool)** – Light grip around the eteeController.
> * **grip_clicked (bool)** – Grip gesture triggered.

### 2.2. Pinch Gesture
> Gesture with trackpad/thumb and index fingers closed on the eteeController. There are 2 variations of pinch: trackpad (pinch with trackpad and index finger) and thumbfinger (pinch with thumb finger and index finger). A pinch gesture is defined by:
> * **pinch_{variation}_pull (uint)** – Analog pressure range for the pinch gesture.
> * **pinch_{variation}_clicked (bool)** – Pinch gesture variation triggered.

### 2.3. Point Gesture
> Gesture with index finger extended and the others closed on the eteeController. There are 2 variations of point: exclude_trackpad (trackpad must not be touched) and independent (trackpad can be used alongside the gesture). A point gesture is defined by:
> * **point_{variation}_clicked (bool)** – Point gesture variation triggered.

## 3. Device State
> * is_right_hand (bool) – Boolean indicating whether the data packet comes from the right (1) or the left (0) eteeController.
> * system_button (bool) – System button pressed.

## 4. Battery State
> * battery_level (uint) – Battery fuel gauge level.
> * battery_charging (bool) – Boolean indicating if the device is plugged in and charging (true) or not (false).
> * battery_charging_complete (bool) – Boolean indicating if the device has finished charging (true) or not (false).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

# Data Packet Structure

## Bit Locations

The location of the parameters in the data packet can be found in the table below.

_**Note**_: When parsing the data, the parameter location within the data packet is given as follows: bit_offset (byte, bit), length_in_bits.

| Location        | Name                           | Type | Range           |
| --------------- | ------------------------------ | ---- | --------------- |
| 0 (0, 0), 1     | system_button                  | bool | 0 – 1           |
| 1 (0, 1), 1     | trackpad_clicked               | bool | 0 – 1           |
| 2 (0, 2), 1     | trackpad_touched               | bool | 0 – 1           |
| 3 (0, 3), 1     | thumb_clicked                  | bool | 0 – 1           |
| 4 (0, 4), 1     | index_clicked                  | bool | 0 – 1           |
| 5 (0, 5), 1     | middle_clicked                 | bool | 0 – 1           |
| 6 (0, 6), 1     | ring_clicked                   | bool | 0 – 1           |
| 7 (0, 7), 1     | pinky_clicked                  | bool | 0 – 1           |
| 8 (1, 0), 1     | thumb_touched                  | bool | 0 – 1           |
| 9 (1, 1), 7     | thumb_pull                     | uint | 0 – 126         |
| 16 (2, 0), 1    | index_touched                  | bool | 0 – 1           |
| 17 (2, 1), 7    | index_pull                     | uint | 0 – 126         |
| 24 (3, 0), 1    | middle_touched                 | bool | 0 – 1           |
| 25 (3, 1), 7    | middle_pull                    | uint | 0 – 126         |
| 32 (4, 0), 1    | ring_touched                   | bool | 0 – 1           |
| 33 (4, 1), 7    | ring_pull                      | uint | 0 – 126         |
| 40 (5, 0), 1    | pinky_touched                  | bool | 0 – 1           |
| 41 (5, 1), 7    | pinky_pull                     | uint | 0 – 126         |
| 48 (6, 0), 8    | trackpad_x                     | int  | 0 – 255         |
| 56 (7, 0), 8    | trackpad_y                     | uint | 0 – 255         |
| 64 (8, 0), 1    | proximity_touch                | bool | 0 – 1           |
| 65 (8, 1), 7    | proximity_value                | uint | 0 – 126         |
| 72 (9, 0), 1    | slider_touched                 | bool | 0 – 1           |
| 72 (9, 1), 7    | slider_value                   | uint | 0 – 126         |
| 80 (10, 0), 1   | grip_touched                   | bool | 0 – 1           |
| 80 (10, 1), 7   | grip_pull                      | uint | 0 – 126         |
| 88 (11, 0), 1   | grip_clicked                   | bool | 0 – 1           |
| 89 (11, 1), 1   | proximity_clicked              | bool | 0 – 1           |
| 90 (11, 2), 1   | tracker_on                     | bool | 0 – 1           |
| 91 (11, 3), 1   | is_right_hand                  | bool | 0 – 1           |
| 92 (11, 4), 1   | battery_charging               | bool | 0 – 1           |
| 93 (11, 5), 1   | slider_up_touched              | bool | 0 – 1           |
| 94 (11, 6), 1   | slider_down_touched            | bool | 0 – 1           |
| 96 (12, 0), 1   | battery_charge_complete        | bool | 0 – 1           |
| 97 (12, 1), 7   | battery_level                  | uint | 0 – 100         |
| 104 (13, 0), 1  | point_exclude_trackpad_clicked | bool | 0 – 1           |
| 105 (13, 1), 7  | trackpad_pull                  | uint | 0 – 126         |
| 112 (14, 0), 1  | point_independent_clicked      | bool | 0 – 1           |
| 113 (14, 1), 7  | grip_force                     | uint | 0 – 126         |
| 120 (15, 0), 1  | pinch_trackpad_clicked         | bool | 0 – 1           |
| 121 (15, 1), 7  | pinch_trackpad_pull            | uint | 0 – 126         |
| 128 (16, 0), 1  | pinch_thumbfinger_clicked      | bool | 0 – 1           |
| 129 (16, 1), 7  | pinch_thumbfinger_pull         | uint | 0 – 126         |
| 137 (17, 1), 7  | trackpad_force                 | uint | 0 – 126         |
| 145 (18, 1), 7  | thumb_force                    | uint | 0 – 126         |
| 153 (19, 1), 7  | index_force                    | uint | 0 – 126         |
| 161 (20, 1), 7  | middle_force                   | uint | 0 – 126         |
| 169 (21, 1), 7  | ring_force                     | uint | 0 – 126         |
| 177 (22, 1), 7  | pinky_force                    | uint | 0 – 126         |

## Data packet definition in the source code

The location of specific values in the data packet are defined in the [`EncodingManager.h`](../blob/main/include/Encode/EncodingManager.h) header file, inside of the [/include/Encode](../blob/main/include/Encode/) folder.

In this file, there are three main enum classes defining the data packet:
* `InputSerialBytePosition`: Defines the byte where the parameter data is located.
* `InputSerialBitPosition`: Defines the relative bit position within the byte.
* `InputSerialBitLength`: Defines the length in bits for each parameter. Generally, the bool parameters are 1 bit, and the numerical/analog parameters are represented as uint8_t values of either 7 or 8 bits.

<p align="right">(<a href="#readme-top">back to top</a>)</p>