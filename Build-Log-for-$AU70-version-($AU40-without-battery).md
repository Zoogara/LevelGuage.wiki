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

## Install the SPIFFS add-on Tools

Random Nerd Tutorials has an excellent instruction page for installing the SPIFFS file system uploader.  Follow the instructions at https://randomnerdtutorials.com/install-esp32-filesystem-uploader-arduino-ide/, the only concern I had was that the tools folder did not exist, so had to be manually created.

## Install the Libraries

Adafruit MPU6050, Arduino_JSON and ESPmDNS can be installed from the standard Arduino library repository using Library Manager.  Select Tools | Manage Libraries... and search for and install each of the 3 libraries.

   ![Library Manager](https://www.dropbox.com/s/mlwpc7pfu9vdt8o/LibraryManager.png?raw=1)
For the other 2 libraries, download the zip files from the Github links https://github.com/me-no-dev/ESPAsyncWebServer and https://github.com/me-no-dev/AsyncTCP

   ![Download Zip](https://www.dropbox.com/s/dckg4gi8dk9xfkm/DownloadZip.png?raw=1)

Import these libraries into Arduino (Sketch | Include Library | Add .ZIP Library... )

## Download the source and supporting files for this project

Download and unzip the project from https://github.com/Zoogara/LevelGuage.  When you unzip the folder make sure to remove -main from the name of the folder - the folder name "LevelGuage" will need to match theme of the Arduino .INO file for it to be opened in the Arduino IDE.

# Assemble the Hardware


