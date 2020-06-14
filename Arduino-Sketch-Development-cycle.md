Using the virtual machine to run Node-RED means that it is not necessary to shutdown either node-red or the Arduino IDE to switch be uploading Arduino sketches, and accessing data from the serial port. Toggling access to the usb port in the virtual machine is all that is needed.

* edit and verify sketch using Standard IDE (or other editor)
* disable access to the USB port used by the Arduino in the VirtualBox vm
  * «menu» Devices ¦ USB ¦ «uncheck» «Arduino usb port device»
* wait a few seconds, then verify that the IDE has found the released USB port
* compile/upload
* if needed, use the Serial Monitor for debugging
* close serial monitor
* enable access to the USB port used by the Arduino in the VirtualBox vm
  * «menu» Devices ¦ USB ¦ «check» «Arduino usb port device»
* view results picked up by the active flows
  * no reload, refresh, or deploy is needed

