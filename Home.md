Welcome to the ESP8266_HX711_OLED wiki!

1. Upload calibration version first.
2. Pick an object with know weight.
3. Run Serial Monitor to write down the readings.
4. Calibration Factor =  Reading / Known Weight
5. Load the FIANL version.
6. Update the following line:
   //REPLACE WITH YOUR CALIBRATION FACTOR
   #define CALIBRATION_FACTOR xxxx.xxxx
7. Test.
8. Enjoy!