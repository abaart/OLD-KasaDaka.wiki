#How to get started with a virtual KasaDaka

As the real KasaDaka runs on a Raspberry Pi, which has a ARM processor, we will need to emulate one. To do this we use QEMU. In the provided zip file, the image, kernel and a shell script is included to run the emulator in a *nix OS. The performance of the VM is comparable to a Raspberry Pi 1.

First, you have to [install qemu](https://en.wikibooks.org/wiki/QEMU/Installing_QEMU), and [download the KasaDaka image files]().

To start QEMU in *nix, just run `./start` in a terminal. For Windows, use the line in the start file in a command prompt, replacing `qemu-system-arm` with `qemu-system-arm.exe`. Your virtual Raspberry Pi will now boot. You can either use the GUI, or use ssh to connect to the VM. Username: `pi` Password: `kasadaka`.

To access the services pre-installed on this image, some ports are 'forwarded' to your host computer.

Service|Source port (virtual)|Host port
-------|---------------------|---------
SSH|22|3022
HTTP|80|3080
Cliopatria|3020|3021
SIP (UDP)|5060|3060
Flask Development mode|5000|3050

Use a SIP client (LinPhone) on your host OS to call the KasaDaka: `kasadaka@127.0.0.1:3060`.
Note: when the keypad does not work, check `Send DTMFs as SIP info`.

##Developing your own voice service
###Inner workings
In order to start developing your own voice services, is it important to understand the inner workings of the KasaDaka.
![KasaDaka architecture](https://raw.githubusercontent.com/abaart/KasaDaka/master/doc/architecture.png)

When a call is placed, the system executes the following steps (see figure 2):  
Text in italics only takes place when setting up the call.

1. Asterisk receives the call from the GSM dongle, answers the call, and connects it to VXI.
Asterisk receives the user's input and forwards it to VXI.
2. VXI requests the configured VoiceXML document from Apache.
VXI requests the configured VoiceXML document from Apache. Together with the request, it
sends the user input.
3. Apache runs the Python program (based on Flask), in which data from the triple store has to
be read or written. Python sends the SPARQL query to ClioPatria.
4. ClioPatria runs the query on the data present, and sends the result of the query back to the
Python program.
5. Python renders the VoiceXML template. The dynamic data is now inserted in the VoiceXML
document, and it is sent back to VXI.
6. VXI starts interpreting the VoiceXML document. In the document there are references to
audio files. It sends requests to Apache for the referenced files.
7. Apache sends a request for the file to the file system.
8. The file is read from the file system.
9. Apache responds with the requested audio files.
10. VXI puts all the audio files in the correct order and plays them back sequentially, sending the
audio to the GSM dongle.
This cycle repeats until the call is terminated.

###Coding your own service
In order to implement your own service, at least the code generating the VoiceXML pages has to be changed, as well as the data in the triple store (Cliopatria). 
The templates used are explained in the Development Guide. Use the Cliopatria web-interface to remove the sample triples, and upload your own. (user/pass: `kasadaka`)

Some tips:
* Fork the KasaDaka repo, and checkout your own fork in `/home/pi/KasaDaka`. This way you can quickly test your changes by just pulling them to the VM.
* Use the Flask development mode. It will automatically reload the web server when it detects a change in the Python files.
* You can also use a SQL database instead of Cliopatria, or use PHP instead of Python, etc.