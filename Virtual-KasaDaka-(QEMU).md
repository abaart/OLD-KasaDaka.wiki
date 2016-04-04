#How to get started with a virtual KasaDaka

As the real KasaDaka runs on a Raspberry Pi, which has a ARM processor, we will need to emulate one. To do this we use QEMU. In the provided zip file, the image, kernel and a shell script is included to run the emulator in a *nix OS. The performance of the VM is comparable to a Raspberry Pi 1.

First, you have to [install qemu](https://en.wikibooks.org/wiki/QEMU/Installing_QEMU).

To start QEMU in *nix, just run `./start` in a terminal. For Windows, use the line in the start file in a command prompt, replacing `qemu-system-arm` with `qemu-system-arm.exe`. Your virtual Raspberry Pi will now boot.

To access the services pre-installed on this image, some ports are 'forwarded' to your host computer.

Service|Source port (virtual)|Host port
-------|---------------------|---------
SSH|22|3022
HTTP|80|3080
Cliopatria|3020|3021
SIP (UDP)|5060|3060

Use a SIP client (LinPhone) on your host OS to call the KasaDaka: `kasadaka@127.0.0.1:3060`.
Note: when the keypad does not work, check `Send DTMFs as SIP info`.

##Developing your own voice service
In order to start developing your own voice services, is it important to understand the inner workings of the KasaDaka.
