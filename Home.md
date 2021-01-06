# Welcome to the LuxLogger wiki!

## How to use it

Functionality is controlled by dedicated 4 DIP switches which are tied to 4 digital ports of the 32u4.

Some DIP switch settings can be combined.

1 ON: Connected to USB serial (mandatory). Will start deleting all stored files from SD card once the terminal program connects to the µC.

1 OFF: No action.

2 ON: Connected to USB serial (mandatory). Will start reading directory information from SD card once the terminal program connects to the µC.

2 OFF: No action.

3 ON: Connected to USB serial (mandatory). Will start reading content from all stored files from the SD card once the terminal program connects to the µC.

3 OFF: No action.

4 ON: Connected to USB serial (optional). Will start logging from sensor data to a new file on SD card. Data is displayed in terminal program if connected. 

4 OFF: Will stop the logging process.

Logic: Switch 1, 2, 3 will take effect only while running setup() e.g. after reset.

## Next steps and ideas

* Reading broadband and IR sensor separately and storing data in a file. Done.
* Considering RTC if memory is sufficient.
