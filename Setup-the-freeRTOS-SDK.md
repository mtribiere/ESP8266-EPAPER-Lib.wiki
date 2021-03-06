In this section, we will download and setup the official ESP8266 freeRTOS-based SDK.<br>
We will assume that you have already a workspace directory called "esp", and a sourced toolchain. If not [click here](https://github.com/mtribiere/ESP8266-EPAPER-Lib/wiki/Get-the-ESP8266-toolchain).

## 1. Setup the SDK

* First you need to clone the official repo from github (This operation could take a while depending on you internet connection)
 ```shell
  $> cd ~/
  $> git clone --recursive https://github.com/espressif/ESP8266_RTOS_SDK.git
```

*  Then automate the sourcing of the SDK
```shell
 $> echo "export IDF_PATH=\"$HOME/esp/ESP8266_RTOS_SDK\"" >> ~/.bashrc
```

> **You need to close and re-open your terminal for change to take effect**

* Now, you will need to install pip2 and all the required dependency
```shell
 $> cd ~/esp
 $> sudo apt install python-pip
 $> python2.7 -m pip install --user -r ~/esp/ESP8266_RTOS_SDK/requirements.txt
```

## 2. Test the installation

To test the installation of the your new SDK, we will compile the get-started example project.

```shell
 $> cd ~/esp/ESP8266_RTOS_SDK/examples/get-started/hello_world
 $> make menuconfig
 ** Change any parameter you'd like ***
 $> make
```

***

The compilation process could take a bit of time, since the entire SDK will have to be compiled for the first time. Consider getting yourself a coffee☕ <br>
### If the compilation was successful, congrats, you have a fully working official ESP8266 SDK at you disposal ! 🥳 



