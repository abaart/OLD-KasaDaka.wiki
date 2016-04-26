### How do I get my VXML file working on (Virtual) Kasadaka (hello world)
...

### My wave files are silent!/Sound problems...  
Asterisk and VXI are very picky about wav files. The following settings (as produced by the flite TTS program) work: Sample rate 8KHz, 16 bit, mono, Codec: PCM 16 LE (s16l)

### When copy pasting the links in vxml files in my browser, it does not work.  
Replace `&amp;` with `&`.

### After some testing, calls don't get picked up anymore.  
This is caused by the VoiceXML interpreter. To fix it, restart it: `sudo /etc/init.d/openvxi restart` and `sudo /etc/init.d/asterisk restart`.


### How do I record voice?  
[We are finding out!](https://wiki.i6net.org/doku.php/vxi_examples:record)


Mail your questions to both of these addresses (to prevent answering the same question twice):  
franditt@gmail.com AND abaart@gmail.com
