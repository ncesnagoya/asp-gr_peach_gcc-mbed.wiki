# Running example programs

## blinky (blink the RGB LED)
`$ cd asp-gr_peach_gcc-mbed/examples/blinky`

`$ make depend; make`

Then, a binary file (asp.bin) will be download automatically to your GR-PEACH.

## httpsample (example for http server)
`$ cd asp-gr_peach_gcc-mbed/examples/blinky`

`$ make depend; make`

Connect your GR-PEACH and your PC by using an Ethernet cable. You can find the IP address assigned to your GR-PEACH in the serial output. Please check the serial output, then access the IP address (e.x. http://192.168.2.30/web_top.htm) by your web browser. 

## Multiple loops program for Arduino programming style.

To run this program, type the following commands.

`$ cd asp-gr_peach_gcc-mbed/examples/multitask_arduino`

`$ make depend; make`

As you know, Arduino provides simple setup-loop programming style. The setup() is called at once when the program starts. After the function, loop() is called. In this example, multiple loop() functions can be defined such like loop1(), loop2(), ... , and loop5(). You should specify the number of loop() you use by 'LOOP_NUM' macro defined in arduino_app.h. For example, '#define LOOP_NUM 3' means that you should define loop1(), loop2() and loop3() in .cpp. Note that you don't need to add CRE_TSK which is static API to create a task in multitask_arduino.cfg because they are defined in ./mbed-lib/arduino-lib/core/arduino_main.cfg.

In default, every loop() functions have same priority (LOOP_PRI = 5). If you expect that every loop() functions run concurrently, use a cyclic handler and irot_rdq() service call as used in this sample.

For more detail specification, refer the specification of TOPPERS/ASP kernel.

# Display serial output from GR-PEACH.

At first, you need to check device name of the serial port by 'ls /dev/tty.usbmodem'.
If the name is tty.usbmodem1412, you can see serial output by the following command.

`$ screen /dev/tty.usbmodem1412 115200`

To exit the screen, type Ctrl A+K.
