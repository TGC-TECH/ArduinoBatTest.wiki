Step 1. Plug in your display according The the circuit diagram and run the i2c scanner found [Here](https://playground.arduino.cc/Main/I2cScanner)

Step 2. Make sure the i2c address in the Arduino control sketch matches that of your display 

Step 3. Make sure your Arduino IDE has both the adafruit GFX and adafruit SSD1306 library installed, this can be done through the library manager

Step 4. Configure the Adafruit library for the 128x64 OLED by Opening the Adafruit_SSD1306 folder that is installed in the Arduino libraries folder. Find Adafruit_SSD1306.h and open it in a text editor. Find the section with the header SSD1306 Displays. Comment out #define SSD1306_128_32 and uncomment #define SSD1306_128_64

Step 5. Upload the sketch to the Arduino 

**Congratulations your Arduino is now prepared!**

You are ready to move on to building the rest of the circuit 
 
