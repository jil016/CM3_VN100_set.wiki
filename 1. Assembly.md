

# Assembly

This repository helps with setup your own stereo-IMU sensor set.

## 1. Hardware list

- FLIR Chameleon3 USB3 camera
  - Model: CM3-U3-13Y3M-CS
  - Quantity: 2
  - [Link](https://www.flir.com/products/chameleon3-usb3/?model=CM3-U3-13Y3M-CS)

<img src="images/IMG_0135.jpeg" alt="IMG_0135" width=300 />



- VectorNav VN-100 Rugged
  - Quantity: 1
  - [Link](https://www.vectornav.com/products/vn-100)

<img src="images/IMG_0140.jpeg" alt="IMG_0140" width=300 />



- Arecont Vision M12 Microlens
  - Arecont Vision MPM M12 Mount 2.8mm Fixed Lens
  - Quantity: 2
  - [Link](https://www.bhphotovideo.com/c/product/1285744-REG/arecont_vision_mpm2_8a_2_8mm_1_2_5_f1_8_m12_mount.html)

<img src="images/IMG_0136.jpeg" alt="IMG_0136" width=300 />



- S Mount (M12) Lens Holder
  - MODEL: ACC-01-5007: Cast Metal S Mount (M12) Microlens Holder with IR Filter
  - Quantity: 2
  - [Link](https://www.flir.com/products/s-mount-m12-lens-holder/?model=ACC-01-5007)

<img src="images/IMG_0137.jpeg" alt="IMG_0137" width=300 />



- micro USB3 to USB3 Cables

  - Quantity: 2

    

- Camera cables with JST connector
  
  - MODEL: ACC-01-3013: 9 PINS, 0.15M GPIO CABLE, JST CONNECTOR
  - Quantity: 2
  - [Link](https://www.flir.com/products/jst-connector/?model=ACC-01-3013)

<img src="images/IMG_0139.jpeg" alt="IMG_0139" width=300 />



- VN-100 Rugged Pigtail Cable, VN-C100-0610
  - Exposes all 10 pins.
  - Contact  support@vectornav.com for purchase.
  - Quantity: 1

<img src="images/IMG_0141.jpeg" alt="IMG_0141" width=150 />

<img src="images/IMG_0142.jpeg" alt="IMG_0142" width=150 />



- TTL2USB Cable/Adapter

  - Cable or light weight adapter

  - Quantity: 1

    <img src="images/USBTTL.jpg" alt="USBTTL" width=200 />

  

- Mounting screws for cameras

  - M2 screws

  

- Wires & Equipments for soldering



------

#### Optional 

- CS to M12 Microlens Adapter
  - Don't need to remove the camera case.
  - You may need lens focus rings as well
  - Quantity: 2
  - [Link](https://www.flir.com/products/cs-to-m12-microlens-adapter/)

<img src="images/IMG_0143.jpeg" alt="IMG_0143" width=300 />



- Lens Focus Ring M12
  - Quantity: 2
  - [Link](https://www.amazon.com/gp/product/B079QQL7FQ/ref=ppx_yo_dt_b_asin_title_o01_s00?ie=UTF8&psc=1)

<img src="images/IMG_0138.jpeg" alt="IMG_0138" width=300 />



## 2. Sensor frame

<img src="images/IMG_0178.jpg" alt="IMG_0178" width=400 />



## 3. Assembly



| <img src="images/IMG_0146.jpeg" alt="IMG_0146" width=250 /> |  <img src="images/IMG_0147.jpeg" alt="IMG_0147" width=250/>  | <img src="images/IMG_0149.jpeg" alt="IMG_0149" width=250 /> |
| :---------------------------------------------------------: | :----------------------------------------------------------: | :---------------------------------------------------------: |
|  1. Remove the outer case, <br/>and split the 2 PCB boards  | 2. Remove 2 mounting screws. <br/>*Push hard to break the screw glue. |             3. Remove the lens mount carefully              |
| <img src="images/IMG_0150.jpeg" alt="IMG_0150" width=250 /> | <img src="images/IMG_0153.jpeg" alt="IMG_0153" width=250 />  |                                                             |
|         4. Install S Mount (M12) Lens Holder & Lens         |                         5. Assembly                          |                                                             |



## 4. Cables for hardware sync

### 4.1 Diagram

- VN100 provides the synchronization signal. 

- Connect sync out and sync in from VN100 (Pin) to GPIO2 (Pin5) of Chameleon3 camera
- Tailor-make the cables to suit the red lines as follows

 <img src="images/diagram.png" alt="diagram"  width=800/>



### 4.2 VN100

- VN100 connector specification

<img src="images/IMU_cable_1.png" alt="IMU_cable_1" width=500 />



- Original cable for vn 100 (to USB) does not provide access to sync out pin. Use VN-C100-0610 instead.

<img src="images/IMU_cable_2.png" alt="IMU_cable_2" width=600 />

<img src="images/IMG_0142.jpeg" alt="IMG_0142_"  width=150 />



### 4.3 Chameleon3 GPIO

- Chameleon3 GPIO connector specification

<img src="images/GPIO.png" alt="GPIO" width=700 />



### 4.4 Connection

<img src="images/cable_connection.png" alt="cable_connection"  width=700 />



- External power for camera is optional