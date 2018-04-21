Follow the circuit diagram below:

Step 1: i2c display 
* VCC to 5v
* GND to GND
* SCL to Arduino pin A5 
* SDA to Arduino pin A4 
![Image from startingelectronics.org](https://startingelectronics.org/tutorials/arduino/modules/OLED-128x64-I2C-display/arduino-oled-connection.jpg)

Step 2: the Voltage divider
If you want you can use a voltage divider such as the one pictured below, which requies slight modifications to the code, however it causes too large a loss of accuracy to make it worthwhile and is there for not recommended, instead simply put  the positive lead of your voltage source to pin A0 and the negative to ground, your voltage source can not increase 5.0V which will limit you to single cell packs for most modern battery technology   
![Image (C) udemy ](https://blog.udemy.com/wp-content/uploads/2014/05/adruino-sketch.png)

Step 3: Buttons
* The values of the resistors used do not really matter as they are simply pulldown resistors to avoid fake button presses: 

* Plus1 goes to pin D12
* PlusPoint1 goes to pin D11
* Pin minus1 goes to pin D10
* pin minuspoint1 goes to D9

<img src="https://docs.google.com/drawings/d/e/2PACX-1vSyEKzZ26YtsYVQUVEPp1SeKQlBrDfvaagVO6Gur3Sz71_vbDCbu8gPxtcTubpAdw9DiUJdrJN1ZdYV/pub?w=1440&amp;h=1080">

Step 4: Mosfet and load 

* The mosfet module enable switch goes to Pin D8


