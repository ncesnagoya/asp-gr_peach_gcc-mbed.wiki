# Get Started by using web compiler

## The Renesas web compiler

- The Renesas web compiler provided by Renesas Electronics Corporation is a web browser based development environment for Gadget RENESAS boards including GR-PEACH.
- It enables application developers to make and build their programs without installing cross compilers on their host computer.
- Fortunately for everyone, it's free of charge! Therefore, it's the easiest way to try programming for GR-PEACH.

![webcompiler](https://raw.github.com/wiki/ncesnagoya/asp-gr_peach_gcc-mbed/images/webcompiler.png)

## How to build by using Web compiler

(1) Visit the website of the web compiler (http://gadget.renesas.com/en/).

![website](https://raw.github.com/wiki/ncesnagoya/asp-gr_peach_gcc-mbed/images/website.png)

(2) Click "Guest Log In". If you will use the web compiler as a usual development environment for GR-PEACH, I recommend you to register to My Renesas for getting a new account.

(3) If you logged in the web compiler as a guest, Select "Accept".

![guest_login](https://raw.github.com/wiki/ncesnagoya/asp-gr_peach_gcc-mbed/images/guest_login.png)

(4) Select "GR-PEACH_TOPPERS_ASP_V1.00.zip" and input your project name. Then, click "Create Project" button.

![selecttemplate](https://raw.github.com/wiki/ncesnagoya/asp-gr_peach_gcc-mbed/images/selecttemplate.png)

(5) You can find your source code tree at Explore.

![explore](https://raw.github.com/wiki/ncesnagoya/asp-gr_peach_gcc-mbed/images/explore.png)

(6) Several examples have been already prepared in the _examples_ directory.

![examplelist](https://raw.github.com/wiki/ncesnagoya/asp-gr_peach_gcc-mbed/images/examplelist.png)

(7) You can specify the target program to be built in the _build_target_ file. As the default, _blinky_ is specified.

![build_target](https://raw.github.com/wiki/ncesnagoya/asp-gr_peach_gcc-mbed/images/build_target.png)

(8) Click "Execute Build" in the right pane to build the program.

(9) During compilation, the following dialog is presented. **NOTICE: Compilation may take over 2 minutes at the first time. Do not close the window and please wait to finish! **

![compile](https://raw.github.com/wiki/ncesnagoya/asp-gr_peach_gcc-mbed/images/compile.png)

(10) When compilation is finished, the following dialog is presented.

![compilefinished](https://raw.github.com/wiki/ncesnagoya/asp-gr_peach_gcc-mbed/images/compilefinished.png)

(11) You can find _blinky.bin_ at the Explore.

![binfile](https://raw.github.com/wiki/ncesnagoya/asp-gr_peach_gcc-mbed/images/binfile.png)

(12) Connect your GR-PEACH to your computer by a micro USB cable. The _MBED_ device would be shown on your computer. If you use Windows PC and your GR-PEACH is not recognized as _MBED_ device, please see https://developer.mbed.org/handbook/Windows-serial-configuration and install the USB-Serial device driver.

![connection](https://raw.github.com/wiki/ncesnagoya/asp-gr_peach_gcc-mbed/images/connection.png)

(13) Click right button on the file, and select _download_. Then, save it to the _MBED_ device.

![downloadbin](https://raw.github.com/wiki/ncesnagoya/asp-gr_peach_gcc-mbed/images/downloadbin.png)

(14) Wait for a minute, and Push the _Reset_ button.

![exetution](https://raw.github.com/wiki/ncesnagoya/asp-gr_peach_gcc-mbed/images/execution.png)

## Trying to build other examples

(1) To change the target program, open the _build_target_ file. Specify the name of an example program. In the following window, _multitask_arduino_ is specified as the target program.

![change_build_target](https://raw.github.com/wiki/ncesnagoya/asp-gr_peach_gcc-mbed/images/change_build_target.png)

(2) Click "Execute Build" in the right pane to build the program. When compilation is finished, the following dialog is presented.

![compilefinished-2](https://raw.github.com/wiki/ncesnagoya/asp-gr_peach_gcc-mbed/images/compilefinished-2.png)

(3) You can find _multitask_arduino.bin_ at the Explore.

![binfile2](https://raw.github.com/wiki/ncesnagoya/asp-gr_peach_gcc-mbed/images/binfile2.png)

(4) Download the binary file to the _MBED_ device. Wait for a minute, and Push the _Reset_ button.

Enjoy!
