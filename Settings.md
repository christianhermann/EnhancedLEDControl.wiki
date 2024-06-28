## General
![Enhanced LEDControl Settings](https://github.com/christianhermann/EnhancedLEDControl/assets/89738195/ce58df9b-e8f0-4d9d-b1c2-31664906103f)
* COM Port: The COM Port is needed to connect to the Arduino. Change to the current one.       
* Marker Range: The marker range indicates where mean values are calculated from the analog input signal. Do not change this unless you know what you are doing.     
* Max Cell Cize: The size of the preallocated data array. Do not change this unless you know what you are doing.
### Storage location of the settings
![2024-06-03 10_01_27-EnhancedLEDControl](https://github.com/christianhermann/EnhancedLEDControl/assets/89738195/c574684b-9e31-4d00-911a-83b27914d1d3)    
* Settings and the LED List are saved under: C:\Users\Public\Documents\EnhancedLEDControl        
### COM Port
![2024-06-24 17_38_34-list_com_ports](https://github.com/christianhermann/EnhancedLEDControl/assets/89738195/5c6ec03b-fe1e-4aed-bbcf-24564e91c3b6)
* Use the list_com_ports.bat script to check which COM Port is connected to the Arduino unit.
## Settings Arduino
### Marker Range
![Markers](https://github.com/christianhermann/EnhancedLEDControl/assets/89738195/2cb45146-d14e-44c6-a81c-a4b902d59d13)
* Only the data inbetween the markers is used to calculate the mean, which will be displayed and saved.
## LEDs
![Enhanced LEDControl Settings](https://github.com/christianhermann/EnhancedLEDControl/assets/89738195/2ddec73a-4e2e-4176-9837-0531336face9)
* The LEDs, their peak wavelengths and filters are stored in the LEDlist.csv. The names are purely cosmetic and may not be the LEDs connected to the Arduino unit. Make sure the names and the LEDs are identical.
## MFLI
![Enhanced LEDControl Settings MFLI](https://github.com/christianhermann/EnhancedLEDControl/assets/89738195/8fc1a7c9-61e8-472f-a7bf-7fb036e7fd84)
* IP Address: The IP address is needed to connect to the MFLI lock-in amplifier. Sometimes the IP changes due to network changes. The current IP can be viewed in the LabOne software.     
![IP](https://github.com/christianhermann/FRETControl/assets/89738195/ef397bc3-0178-48ce-8566-9a90059d6a88)
* Device ID: The serial number of the amplifier. Do not change this unless you are changing the amplifier.
* Port: Port of the amplifier. Do not change this value. The current port can be seen in the LabOne software.
* API Level: The API level required to communicate with the amplifier. Do not change.
* Check Connection: Test if FRETControl is able to connect to the MFLI Lock-In amplifier with the current settings.