1. Download Arduino IDE for your OS - [arduino.org/downloads](http://www.arduino.org/downloads) and install (.exe file on Windows / install.sh on GNU/Linux)

2. Add Board Manager - open IDE and copy "http://arduino.esp8266.com/stable/package_esp8266com_index.json" into "Additional Boards Manager URLs" field in "File" > "Preferences" tab, then open "Tools" > "Board: [XY]" > "Boards Manager...", find "esp8266 by ESP8266 Community", select latest version and click "Install"

3. Connect board to computer and check if there's  'Board: "NodeMCU 1.0 (ESP-12E Module)"' in "Tools" tab (+ on GNU/Linux - check, if "Tools" > "Port" is set to "/dev/ttyUSB[X]" and type in terminal "sudo usermod -a -G dialout [your username]")