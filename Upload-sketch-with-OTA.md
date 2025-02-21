See example [https://github.com/JAndrassy/ArduinoOTA/blob/master/examples/OTEthernet/OTEthernet.ino](https://github.com/JAndrassy/ArduinoOTA/blob/master/examples/OTEthernet/OTEthernet.ino)

- First upload this example to the arduino mega the standard way via usb. 
- Change the mac if needed.
- Check in the monitor which ip address is assigned to the arduino.
- Edit C:\Users\\&lt;user&gt;\AppData\Local\Arduino15\packages\my_boards\hardware\avr\programmers.txt and add the ip address
- In Tools, Board: , choose my_boards-avr (in Sketchbook), Arduino Mega 2560 (Optiboot)
- In Tools, Programmer:, choose Arduino OTA (ip)
- **Make sure that Serial Monitor is closed!!! If not there is a chance that the arduino is reset too soon and as result a corrupted sketch is flashed.** If that happens, you must upload your sketch again via USB.
- In Sketch, choose Upload Using Programmer

![image](https://github.com/user-attachments/assets/2fd12e7e-dd0b-49e5-991b-2d5e2c27d098)

![image](https://github.com/user-attachments/assets/474efaf2-0b9f-48e2-9d9e-3bdf2a7fd422)

![image](https://github.com/user-attachments/assets/df8c63a9-03b9-4d85-a350-ec58d1dffd2d)

![image](https://github.com/user-attachments/assets/3a66dc25-81f8-44d9-91a5-e02564746162)

![image](https://github.com/user-attachments/assets/0f1d6d0f-54b2-455b-b72e-d686e9de6c8a)

- Make sure that the code to make OTA possible is incorporated in your sketch. See the example above. Without that code, OTA is not possible and upload over USB is the only way to upload a new sketch.
