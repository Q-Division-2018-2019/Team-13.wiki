##  Problem Definition

Design an automated, compact, user friendly beach cleaning machine which collects two types of wastes such as plastics and paper and works in dry areas of beach. The machine must be designed such that it should cost less than 8000 rupees and must not exceed 10kgs in weight. The maximum estimated speed of the machine is 2m/minute and its maximum waste holding capacity must be 30 to 50 grams. The maximum area of the beach to be clean must be less than 50sq.ft. The size of the waste material must be maximum 15cm*5cm. The machine must have a function of indicating using buzzer that the waste bin is full and also unload the waste collected in garbage bin using remote controlled. The machine must crush the waste materials collected. The machine must also give an indication through LED light when it detects some sort of wastes. The bot must also sense living organisms and avoid harming them.


## Inputs and Outputs of the systems

|Sl.No.|Inputs    |Outputs    |
|------|----------|-----------|
|1.| Electrical Energy|Sound and Heat|
|2.| Plastic and Paper| Crushed waste|
|3.| Data|LED and buzzer|

## Black Box

![](https://www.guru99.com/images/stories/blackbox.png)

![](https://user-images.githubusercontent.com/46923763/52626157-98a0cf00-2ed8-11e9-8a82-142f60be72fc.jpg)



***
# Functions of the system
1.Sense the waste.

2.Collect the waste.

3.Crushing.

4.Buzzer indication. 

5.Unloading waste.

# Functional structure

![](https://user-images.githubusercontent.com/46923763/52626210-b2daad00-2ed8-11e9-99a6-aaeb79aec0a7.jpg)
***
## Functional structure [write detailed system subfunctions for each user case]
|User case|Sub functions|
|---------|-------------|
|Sense the waste|Detect the waste, Give indication|
|Collect the waste|Pick the waste|
|Crushing| Crush waste at particular intervals of time, Put waste in the bin|
|Indication when bin is full|Detect waste level in the bin, indication, stop collecting waste|
|Unloading waste|Receive signal, Lift the bin and rotate to dump waste, Go back to original position| 

***

# Glass Box

![](https://user-images.githubusercontent.com/46923763/52657687-38814b80-2f1f-11e9-871f-f1c919c2c9a8.jpg)


## Morphological chart by exploring the other alternative means of achieving the sub functions
|Sub functions|Mean 1|Mean 2|Mean 3|Mean 4|
|-------------|------|------|------|------|
|Detection of waste|Radar sensing![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcS8lVqYb0FzfPg_gaSzhjy1EmqhANi6XNHuh5dOnsOyjQJZGMFS)|Camera sensor![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcR9XmXlGUAWB2Mbh3sXX64Sj20nJ0aOSTdTTkaxwwi0r0Fi7rkg)|Photoelectric sensor![](https://5.imimg.com/data5/TR/LD/MY-3905351/photoelectric-sensor-switch-250x250.jpg)|Ultrasonic sensor![](https://ae01.alicdn.com/kf/HTB1K9qwCFuWBuNjSszbq6AS7FXal/Ultrasonic-Sonar-Module-Radiolink-Transmitting-Receiving-Hybrid-Ultrasonic-Sensor-SU04-for-PIXHAWK-MINI-PIX-Flight-Controller.jpg_640x640.jpg)|
|Indication|Light indication![](https://www.sparkpcb.com/images/watermarked/1/detailed/2/16mm_220V_AC_Green_Colour_Panel_LED_Light_Indicator1.jpg)|Buzzer indication![](https://sc01.alicdn.com/kf/HTB1lgqrb5AKL1JjSZFoq6ygCFXaG/AD22-22MSD-Buzzer-indicator-light-with-CE.jpg_350x350.jpg)|LCD display![](https://5.imimg.com/data5/VG/FY/MY-43948449/16-x-2-lcd-display-500x500.jpg)|Combination of light and buzzer|
|Picking waste|Shovel loader![](https://www.toyota-industries.com/csr/environment/technology/items/02_10.jpg)|robotic arm![](https://www.trossenrobotics.com/Shared/Images/Product/PincherX-100-Robot-Arm/pin100_1.jpg)|3 Jaw gripper![](https://d2t1xqejof9utc.cloudfront.net/screenshots/pics/16981456eca6e1498eb96dc9785f1c33/large.JPG)|raking system![](http://www.beachcleaner.com/uploads/5/8/9/9/5899959/giphy-2_orig.gif)
|crushing|Spring crusher![](http://people.duke.edu/~hueckel/projects/spring%20data/spring%20crusher%20schematic.jpg)|Hammer crusher![](https://st.mascus.com/imagetilewm/product/53e55bbb/hammer-ck21-p-hydraulic-multip,64a429a4.jpg)|Roller crusher![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSm8PVaft8qcJWEx6jABG7PXrlPcQ1syC4YEOqalPH_Fc8vqhv4)|Impact crusher![](https://www.911metallurgist.com/blog/wp-content/uploads/2016/02/impact_mill_crusher.png)|
|Put waste in bin|conveyor belt![](https://sc02.alicdn.com/kf/HTB1HVzLSpXXXXcnXXXXq6xXFXXXJ/China-manufacturer-harga-motorized-roller-conveyor-belt.jpg_350x350.jpg)| robotic arm![](https://www.trossenrobotics.com/Shared/Images/Product/PincherX-100-Robot-Arm/pin100_1.jpg)|Gravity(sliding)![](https://image.slidesharecdn.com/dust-110112033552-phpapp02/95/dust-suppression-system-46-728.jpg?cb=1294803570)|
|Detect waste level in bin|Radar sensing![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcS8lVqYb0FzfPg_gaSzhjy1EmqhANi6XNHuh5dOnsOyjQJZGMFS)|Camera sensor![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcR9XmXlGUAWB2Mbh3sXX64Sj20nJ0aOSTdTTkaxwwi0r0Fi7rkg)|Photoelectric sensor![](https://5.imimg.com/data5/TR/LD/MY-3905351/photoelectric-sensor-switch-250x250.jpg)|touch sensors![](https://ae01.alicdn.com/kf/HTB1nmosNpXXXXcpXXXXq6xXFXXXC/10PCS-Light-Touch-Switch-Module-Capacitive-Touch-Sensor-TTP223B-Digital-Sensor-for-Arduino-Touch-module.jpg_640x640.jpg)|
|Indication of bin being full|Light indication![](https://images-na.ssl-images-amazon.com/images/I/616K6QCzQSL._SL1149_.jpg)|Buzzer indication![](https://sc01.alicdn.com/kf/HTB1lgqrb5AKL1JjSZFoq6ygCFXaG/AD22-22MSD-Buzzer-indicator-light-with-CE.jpg_350x350.jpg)|Audio indication![](https://www.cui.com/products/image/getproductimage/230?typecode=mw)|7 Segment display![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTY-9E74lljdHykgtFUFjjoMja-cYY29imguTMdm8zQJwW11KjF)|
|Receive signal|Remote controlled![](https://cdn.sparkfun.com//assets/parts/1/3/1/4/0/14865-Infrared_Remote_Control-01.jpg)|cell phone controlled![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSRHnohwGRB4XPRxgJ15RaclFp12g-AP_kY8jrju96CU4dhgt_l)|Voice controlled![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTwadjB5qBQBmIr_LqH576EPXY8fHM-0nX9a9iBieSx6lOHmDk5)|Joystick![](https://i.ebayimg.com/images/i/273505907537-0-1/s-l1000.jpg)|
|lifting and rotating|![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQWkcaYNSDCtxZhr_c8_ujDitznak-V1bJoseHOaumgKZNMv0dKhA)|DC motors and processors![](https://5.imimg.com/data5/KA/HR/MY-8716310/rs-775-7000rpm-12v-dc-motor-500x500.jpeg)|AC motors![](https://3.imimg.com/data3/GS/KM/MY-9156999/window-ac-motor-500x500.jpg)|Springs ![](https://www.researchgate.net/profile/Kwon-Hee_Kim/publication/264143754/figure/fig6/AS:295893040418821@1447557806186/Operation-of-screw-nut-spring-mechanism.png)|

***
# Concept designing based on the means selected for various sub functions

## CONCEPT DESIGN : 1

![](https://user-images.githubusercontent.com/46914317/52654339-c6593880-2f17-11e9-8e80-4931b827d3bb.jpg)

## CONCEPT DESIGN : 2

![](https://user-images.githubusercontent.com/46914317/52656759-0242cc80-2f1d-11e9-9f40-976b2eb59724.jpg)

## CONCEPT DESIGN : 3

![](https://user-images.githubusercontent.com/46914317/52683952-88d1cb00-2f6a-11e9-9287-9beb9cc097d7.jpg)

## CONCEPT DESIGN : 4

![](https://user-images.githubusercontent.com/46950344/52684698-15ea3500-2f15-11e9-8750-c969ed11e7a6.jpg)





















