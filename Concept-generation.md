##  Problem Definition

Design an automated, compact, user friendly beach cleaning machine which collects two types of wastes such as plastics and paper and works in dry areas of beach. The machine must be designed such that it should cost less than 8000 rupees and must not exceed 10kgs in weight. The maximum estimated speed of the machine is 2m/minute and its maximum waste holding capacity must be 30 to 50 grams. The maximum area of the beach to be clean must be less than 50sq.ft. The size of the waste material must be maximum 15cm*5cm. The machine must have a function of indicating using buzzer that the waste bin is full and also unload the waste collected in garbage bin using remote controlled. The machine must crush the waste materials collected. The machine must also give an indication through LED light when it detects some sort of wastes. The bot must also sense living organisms and avoid harming them.


## Inputs and Outputs of the systems

|Sl.No.|Inputs    |Outputs    |
|------|----------|-----------|
|1.|(ENERGY) Electrical Energy|(ENERGY) Sound and Heat|
|2.|(MATERIAL) Plastic and Paper|(MATERIAL) Crushed waste|
|3.|(DATA) Program to sense waste|(DATA) LED and Buzzer|

## Black Box

![](https://www.guru99.com/images/stories/blackbox.png)
![](https://user-images.githubusercontent.com/46914317/52536240-d89f6f00-2d7d-11e9-88ee-a98f883d56df.jpg)
***
# Functions of the system
1.Waste sensing.

2.Crush waste.

3.Buzzer indication. 

4.Unloading waste.

5.Sense living organisms.

***
## Functional structure(write detailed system, subfunction for each use case)

|User cases|Sub functions|
|----------|-------------|
|Waste sensing|Sense the waste, give light indication, collect the waste, put it into the bin|
|Crushing waste|Sense the material, crush it, crush only one item at a time|
|Buzzer indication|Detect the waste level in the bin, activate the buzzer, stop collecting waste|
|Unloading waste|Receive signals from remote, lift the bin and rotate towards garbage collecting bin, go back to original position|
|Sense living organisms|Sense any living organism, turn over other direction , continue collecting waste|

***
## Morphological chart exploring the alternative means of achieving the subfunctions
|Functions|Mean 1|Mean 2|Mean 3|Mean 4|Mean 5|
|---------|------|------|------|------|------|
|waste sensing|sensors with LED light indication|cameras or vision tests|remote sensors|contact switches|ultrasonic sensors|
|crushing waste|sensors and hydraulic press|
|buzzer indication|
|unloading waste|
|sense living organisms|









