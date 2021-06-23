# Prepare the Software Environment

## Download and Install Arduino IDE

Download the appropriate version of Arduino IDE for your operating system from https://Arduino.cc

This build was tested with version 1.8.15 for MacOS.

The Arduino IDE comes with the WiFi library needed for this project pre-installed.

## Install ESP32 Board Add-on

1. In the Arduino IDE open Preferences (File | Preferences on Windows, Arduino | Preferences on Mac)

   ![Preferences](https://www.dropbox.com/s/7qbd1b9jzyb4off/Preferences.png?raw=1)

2. In the Additional Boards Manager URLs add: https://dl.espressif.com/dl/package_esp32_index.json, then click OK

   ![](https://www.dropbox.com/s/qbxahc70re9p9z0/BoardManagerURL.png?raw=1)

   Any additional URLs should be separated by a comma.

3. Open the Boards Manager (Tools | Board: | Boards manager...

   ![](https://www.dropbox.com/s/wm85f63k20aijiu/BoardManagerMenu.png?raw=1)

4. Search for esp32 and choose Install for board "esp32 by Espressif Systems"

   ![](https://www.dropbox.com/s/5wzzeobghntrwzd/ESP32Install.png?raw=1)
