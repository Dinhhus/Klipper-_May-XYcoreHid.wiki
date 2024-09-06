Cài firmware cho Mega2560
+ Ảduino Uno không make đc firmware vì lỗi tràn bộ nhớ (không đủ bộ nhớ chương trình)
+ Cài đc cho Mega2560
Building and flashing the micro-controller
To compile the micro-controller code, start by running these commands on your host device:

cd ~/klipper/
make menuconfig
The comments at the top of the printer configuration file should describe the settings that need to be set during "make menuconfig". Open the file in a web browser or text editor and look for these instructions near the top of the file. Once the appropriate "menuconfig" settings have been configured, press "Q" to exit, and then "Y" to save. Then run:

make
If the comments at the top of the printer configuration file describe custom steps for "flashing" the final image to the printer control board then follow those steps and then proceed to configuring OctoPrint.

Otherwise, the following steps are often used to "flash" the printer control board. First, it is necessary to determine the serial port connected to the micro-controller. Run the following:

ls /dev/serial/by-id/*
It should report something similar to the following:

/dev/serial/by-id/usb-1a86_USB2.0-Serial-if00-port0     (Cài lại lần 2 thì USB không có 2.0)
It's common for each printer to have its own unique serial port name. This unique name will be used when flashing the micro-controller. It's possible there may be multiple lines in the above output - if so, choose the line corresponding to the micro-controller. If many items are listed and the choice is ambiguous, unplug the board and run the command again, the missing item will be your print board(see the FAQ for more information).

For common micro-controllers with STM32 or clone chips, LPC chips and others it is usual that these need an initial Klipper flash via SD card.

When flashing with this method, it is important to make sure that the print board is not connected with USB to the host, due to some boards being able to feed power back to the board and stopping a flash from occuring.

For common micro-controllers using Atmega chips, for example the 2560, the code can be flashed with something similar to:

sudo service klipper stop
make flash FLASH_DEVICE=/dev/serial/by-id/usb-1a86_USB2.0-Serial-if00-port0
sudo service klipper start

  (Cài lại lần 2 thì USB không có 2.0)
Vào màn hình của mainsail copy config_examples/generic_ramps vào thay cho printer.cfg
sửa mục [mcu] thành ttyACM0 (cài lại lần 2 thì lại là ttyUSB0)
Bỏ phần heat bed đi là ok.